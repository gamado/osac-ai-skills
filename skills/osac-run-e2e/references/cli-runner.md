# CLI (pytest) suite runner

**Read this before running pytest suites.** Everything here is proven on
CI-replica deployments; each deviation noted below cost a failed run.

## The runner wrapper

Keep a wrapper script on the host (e.g. `/root/run-e2e.sh`) so every run
uses the same contract:

```bash
#!/bin/bash
# Usage: run-e2e.sh <evidence-dir>/run-name.log <pytest args...>
# Writes junit XML next to the log; artifacts owned by the test user after.
log=$1; shift
dir=$(dirname "$log"); name=$(basename "$log" .log)
mkdir -p "$dir"
podman run --rm --network host \
  -v <osac-checkout>:/osac:z \
  -v /etc/resolv.conf:/etc/resolv.conf:ro \
  -v /etc/gai.conf:/etc/gai.conf:ro \
  -v <kubeconfig>:/kube/config:ro,z \
  -v <osac-cli>:/usr/local/bin/osac-cli:ro,z \
  -v "$dir":/results:z \
  -e KUBECONFIG=/kube/config -e OSAC_VM_KUBECONFIG=/kube/config \
  -e OSAC_NAMESPACE=osac -e OSAC_CLI_PATH=/usr/local/bin/osac-cli \
  -e UV_PROJECT_ENVIRONMENT=/tmp/venv \
  -w /osac localhost/osac-e2e-runner:local \
  bash -c "uv sync --frozen -q && uv run pytest -p no:cacheprovider -rA --junitxml=/results/${name}.xml $*" \
  > "$log" 2>&1
rc=$?
echo "pytest exit=$rc"
exit "$rc"
```

Contract points (each one is load-bearing):

- **Scope: this wrapper is for VMaaS rows on single-cluster
  environments**, where the VM cluster *is* the management cluster —
  that is why `OSAC_VM_KUBECONFIG` points at the same kubeconfig. The
  stretched networking suites use that variable to identify a
  **separate** VM cluster; do not run them through this wrapper
  unmodified — mount and point the variable at the VM cluster's
  kubeconfig instead.

- **`--network host` + `/etc/resolv.conf:ro` mount**: lab hypervisors
  resolve cluster names through a loopback dnsmasq; podman silently
  replaces loopback resolvers with corporate DNS even in host-network
  mode. Without the mount, every test fails at setup with
  "couldn't get current server API group list".
- **`/etc/gai.conf:ro` mount**: needed when the cluster's ingress names
  resolve dual-stack but the host has no IPv6 route — the file (staged
  by `osac-test-env`) makes glibc prefer IPv4 so Python's WebSocket
  client connects. Harmless to mount everywhere.
- **`OSAC_CLI_PATH` points at the mounted CLI** built from the ref under
  test — the CLI baked into the runner image may be older.
- **junit XML next to the log** (`--junitxml=/results/...`): the results
  of record. Parse `tests=`/`failures=`/`errors=`/`skipped=` attributes
  from it.
- **The wrapper reports and propagates the container's exit code**
  (`pytest exit=` in the log, and the wrapper exits with it). The code
  is the container command's exit — pytest's when pytest ran, but a
  shell-level failure (e.g. 127, command not found) when it did not.
  Treat any non-zero as "read the junit before concluding".
- `chown` the evidence dir to the host's test user afterwards if runs
  happen as root.

## Execution rules

- **Sequential only** (`-n 0`): suites share tenant state; parallel runs
  race. Cross-cluster parallelism is fine.
- **Long runs** must be nohup'd with a completion marker line and polled
  by a watcher loop; SSH links to lab hosts drop.
- **Fresh tenant-creating runs** on a shared cluster: nothing special for
  pytest (it uses the installer's seeded tenants), but the UI flows have
  their own index rule — see [ui-container.md](ui-container.md).
- **Big logs**: the console suite logs every serial-console chunk at
  INFO and produces multi-megabyte logs; trim before publishing
  (head + tail + a note where the full log lives).

## Interpreting results

```
testcases=$(grep -o "<testcase" <xml> | wc -l)
failures=$(grep -o "<failure" <xml> | wc -l)
errors=$(grep -o "<error" <xml> | wc -l)
skipped=$(grep -o "<skipped" <xml> | wc -l)
```

A suite is green when `failures=0` and `errors=0`. Expected skips exist
(e.g. the name-uniqueness suite hard-codes four `@pytest.mark.skip`
markers: one projects-feature, three JWT-permission) — they skip in
every environment, CI included; report them as skips, not failures.

## Known environment-sensitivity

`test_console.py::test_console_serial_websocket` fails deterministically
on loaded hosts where the serial-console boot flood (~150k+ tiny frames)
outpaces the Python client's read loop: the client's pong to the console
proxy's keepalive ping is delayed past the proxy's 10s `PongTimeout`
and a healthy session is torn down (`BrokenPipeError`). It passes on
CI-topology environments (fresh SNO from the `sno-4-22` flavor) and on
idle hosts. Root cause and a 120s-timeout experiment are documented in
the QE evidence for VM-04; the fix belongs in the console proxy
(idle-only pinging or a longer, values-exposed pong timeout).
