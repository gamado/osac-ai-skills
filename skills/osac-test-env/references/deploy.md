# Deploy — boot the SNO and install the release

Path names below use `<name>` for the clone name chosen in preflight —
the kubeconfig, API domain and UI route all derive from it and from the
host's cluster-tool setup; discover them from the boot output rather
than assuming the literals shown as examples.

## Boot the cluster

```bash
cd <cluster-tool-dir>
python3 cluster-tool boot --flavor sno-4-22 --name <name> \
  --pull-secret <pull-secret-path>
```

- Run under nohup with a log; poll for the `Cluster "<name>" ready!`
  marker (~5 minutes). The readiness gate includes cluster health and
  all OpenShift operators — nothing else should start before it.
- The clone's kubeconfig lands at `~/.kube/<name>.kubeconfig`; the
  cluster's names (e.g. `api.test-infra-cluster-<name>.redhat.com`)
  resolve only on the host itself, through the cluster-tool dnsmasq.
- **Flavor sourcing — check local copies before downloading anything**
  (the flavor is ~52 GiB and the quay repository is private). Try in
  this order:
  1. **Already on the host**: look for the flavor directory under the
     cluster-tool data path (e.g. `/home/cluster-tool/flavors/<flavor>`)
     and its entry in `~/.config/cluster-tool/state.json`. If present,
     `boot` needs no download at all.
  2. **Sibling lab host that has run this flow** (no quay credentials
     needed): `rsync -a --partial --append-verify` of the flavor
     directory from the sibling's cluster-tool data path, sha256-verify
     the tree against the source, and copy the flavor's `state.json`
     entry if the target host has none. Lab-side transfers of tens of
     GiB finish in minutes — see [rebuild.md](rebuild.md).
  3. **Pull from quay — only when the flavor is absent everywhere or a
     newer flavor version is actually needed**:
     `cluster-tool pull quay.io/osac-project/cluster-flavors:sno-4-22`
     (~10 min). The repository is private: it requires
     `podman login quay.io` on that host with an account that has read
     access to the `osac-project` org (the user's or team's quay
     account — never stored in this skill). Registry digest checks
     need that same login; the credential-free integrity check is the
     sha256 of a transferred flavor tree against its source host.
  The flavor is versioned by OCP version (the tag, e.g. `sno-4-22`),
  not by OSAC RC — the RC is installed on top afterwards, so a local
  flavor stays valid across RCs of the same OCP version. Download a
  new flavor only when CI declares one the host does not have:
  `sno-4-22` is what CI's VMaaS workflow declares as its default
  flavor (the `flavor-image` input of `e2e-vmaas-full-install.yml` in
  `osac-test-infra`) — check there when CI moves to a newer flavor.
- The verification gates below assume `helm` and `oc` exist on the
  host; install them first if missing.

## Install the release under test

Pick the release first: the user's pinned version, or the latest RC:

```bash
git ls-remote --tags origin 'osac/v*-rc*' | sort -V | tail -1
```

Confirm the choice with the user, then:

```bash
git clone https://github.com/osac-project/osac.git   # or existing checkout
cd <osac-checkout>
git fetch origin --tags --force
git checkout <release-tag>          # e.g. osac/v0.5.0-rc.2

# Pin image tags when the tag's values carry build-SHA tags instead of
# release tags. Find the SHA in the tag's own values (example uses the
# 0.5.0-rc.1 release, whose values carried sha-a48f36e):
#   git show <release-tag>:osac-installer/values/vmaas-ci/instance.yaml \
#     | grep 'tag: sha-'
# Then rewrite it to the release tag — the two name the same images;
# verify by comparing digests:
#   skopeo inspect ghcr.io/osac-project/osac-operator:sha-<sha> | \
#     grep -o '"Digest":[^,]*'
#   skopeo inspect ghcr.io/osac-project/osac-operator:<version> | \
#     grep -o '"Digest":[^,]*'    # must match
# Keep the change local only — never commit it:
git grep -l 'sha-<sha>' -z | xargs -0 -r sed -i 's/sha-<sha>/<version>/g'

KUBECONFIG=~/.kube/<name>.kubeconfig \
  make -C osac-installer install PLATFORM=openshift PROFILE=vmaas-ci NS=osac
```

- The license must be at `osac-installer/values/vmaas-ci/license.zip`
  before the install (gitignored; keep it out of commits). Check its
  validity date — subscription manifests expire, and an expired one
  degrades AAP after install (the active manifest expires 2027-01-01;
  get the replacement from the subscription console).
- Expect ~30–45 minutes. The AAP bootstrap job retries before going
  Complete (~12 min) — earlier Error pods in its history are normal.
- Run under nohup with a log and a process watcher; the installer's
  own first step queries the cluster and aborts if unreachable, which
  doubles as a kubeconfig sanity gate.

## Verification gates

All four must hold before declaring the environment ready:

```bash
export KUBECONFIG=~/.kube/<name>.kubeconfig
helm list -A                        # osac, osac-deps, osac-infra: deployed
oc -n osac get deploy -o custom-columns=IMG:.spec.template.spec.containers[0].image \
  --no-headers | sort -u            # deployments at the release's image tags
oc get jobs -n osac                 # osac-aap-bootstrap: Complete
curl -sk -o /dev/null -w "%{http_code}\n" \
  https://osac-ui-osac.apps.<cluster-domain>/   # 200 — domain from boot output
```

Also confirm `osac-aap-api-token` exists in the `osac` namespace.

## Tooling to stage alongside (for osac-run-e2e)

Both halves of the test tooling, before the first run:

**CLI half:**
- The e2e runner image `localhost/osac-e2e-runner:local`. There is no
  published registry copy — source it in this order:
  1. **Local cache on the hypervisor** (e.g.
     `/root/images/osac-e2e-runner.tar`): if present, `podman load`
     it and skip the download. Fresh deployments on the same host
     reuse it; re-fetch only when a newer build is needed.
  2. **Copy from a sibling lab host**:
     `ssh <sibling> 'podman save localhost/osac-e2e-runner:local' |
     podman load` — and save the result to the local cache for next
     time.
  3. **Build from source** (no sibling available):
     `git clone https://github.com/osac-project/osac-test-infra &&
     podman build -t localhost/osac-e2e-runner:local .` in that
     checkout (its root Containerfile is the runner image).
- The osac CLI built from the same ref:
  `GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build ./cmd/osac` in
  `fulfillment-service`.
- An IPv4-preference `/etc/gai.conf` for the runner container when the
  cluster's ingress names resolve dual-stack without an IPv6 route:
  `precedence ::ffff:0:0/96  100`.

**UI half:**
- The Playwright image matched to the checkout's `@playwright/test`
  version (see `osac-run-e2e`'s UI reference) — pull once per host.
- `node_modules` in the `osac-ui` checkout: one
  `pnpm install --frozen-lockfile` inside the container (see the UI
  reference's preparation section).
