---
name: osac-run-e2e
description: Run OSAC e2e test suites (pytest CLI and Playwright UI) in containers against a deployed cluster, the way CI runs them. Use when the user wants to run VMaaS/CaaS/BMaaS tests, run a specific VM-X scenario suite, execute pytest or Playwright suites on a lab cluster, or asks how tests are executed in CI.
metadata:
  version: "0.1.0"
---

# osac-run-e2e — run OSAC e2e suites in containers

Run the OSAC e2e suites against a deployed cluster using the same
containerized execution CI uses: pytest suites in the e2e runner
container, UI (Playwright) suites in the official version-matched
Playwright container. No host-installed Python or Node.

## When to Use

- "Run the VMaaS tests" / "run the sanity suite on my cluster"
- "Run VM-X" (a scenario row from the QE tracker)
- "Run the pytest / Playwright / UI tests"
- "How does CI run the tests?" / "run tests the CI way"

## Prerequisites (preflight)

1. **A deployed OSAC cluster** and its kubeconfig. If the user has no
   cluster yet, the `osac-test-env` skill provisions a CI-replica
   environment.
2. **The e2e runner image** (`localhost/osac-e2e-runner:local`) present
   on the host. It bundles uv, Python deps, grpcurl and virtctl, and is
   built from the `osac-test-infra` runner Containerfile. There is no
   published registry copy — source it in order: a local tar cache on
   the host, a `podman save | podman load` copy from a sibling lab
   host, or a build from the Containerfile (full order in the
   `osac-test-env` deploy reference).
3. **The osac CLI matching the release under test** — build it from the
   same git ref the cluster was installed from
   (`GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build ./cmd/osac` in
   `fulfillment-service`). Version skew between CLI and server can cause
   spurious failures.
4. **Test code from the ref under test** — a checkout of the `osac`
   mono-repo at the same tag/commit the cluster runs. The suites live in
   `tests/e2e/`.

## Running CLI (pytest) suites

Read [references/cli-runner.md](references/cli-runner.md) before the
first run. It contains the proven runner wrapper (junit XML written next
to each log, the release-matched CLI mounted in, the host resolver
mounted in), the evidence directory layout, and the execution rules:

- Run suites **sequentially** (`-n 0` disables xdist). The suites share
  tenant state on the cluster; parallel runs race each other. The only
  safe parallelism is across clusters.
- Judge results by **junit counts**. The wrapper propagates the
  container's exit code — treat any non-zero as "read the junit and the
  log before concluding" (a shell-level failure such as 127 means
  pytest never ran at all).
- Use nohup + a completion marker + a watcher for anything longer than a
  few minutes; lab links drop and host-side work must survive.

## Running UI (Playwright) suites

Read [references/ui-container.md](references/ui-container.md) before the
first run. It contains the containerized UI method (validated
end-to-end on a CI-replica deployment): the official Playwright image
**version-matched to the repo's `@playwright/test`**, pnpm reusing the
checkout's node_modules, and the gotchas that each cost a failed run to
learn:

- podman replaces the host's loopback DNS resolver even with
  `--network host` — mount `/etc/resolv.conf` read-only.
- The OSAC-8018 bootstrap config (`OSAC_E2E_TENANT_BOOTSTRAP_CONFIG`)
  requires an authenticated private CLI session that must be **freshly
  logged in and mounted read-write** — its tokens refresh at use time.
- Flows that create tenants need a **fresh `--instance` index per
  attempt** — deleted tenant names are tombstoned by design.
- `delete_vm` needs the run-state file `create_vm` writes to `/tmp` —
  mount a shared host directory as `/tmp` in both containers.
- The checkout must have `node_modules` (one `pnpm install
  --frozen-lockfile` inside the container).

## Scenario-to-suite mapping

The QE tracker's VM-X rows map to suites and flows; the mapping of
record is the tracker's "Automated (partial) coverage" column, which
names the pytest files and Playwright flows per row. The tracker sheet
itself — name, link and conventions — is identified in the
`osac-test-evidence` skill. When asked to "run VM-06", open the
tracker, resolve the row's mapped files and flows from that column,
then execute both the CLI and UI halves. If you cannot read the sheet
(no integration or access), ask the user for the row's mapped files
and flows. If a row's mapping looks
stale (a named test does not exist), surface it — do not silently
substitute.

## What this skill does NOT do

- Deploy or provision anything (use `osac-test-env`).
- Publish results to Drive or the tracker (use `osac-test-evidence`).
- Modify test code.
