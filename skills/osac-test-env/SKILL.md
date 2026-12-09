---
name: osac-test-env
description: Provision a disposable OSAC test environment on a lab hypervisor - boot a single-node OpenShift cluster from the sno-4-22 cluster-tool flavor and install the OSAC release under test on it, replicating the CI topology. Use when the user wants a test environment for RC or release testing, asks to deploy an OSAC release on a lab host, wants a CI-like or CI-replica environment, or wants to rebuild or refresh a test cluster.
metadata:
  version: "0.1.1"
---

# osac-test-env — CI-replica test environment

Provision a disposable test environment that replicates what CI uses:
a fresh single-node OpenShift cluster booted from the `sno-4-22`
cluster-tool flavor, with the OSAC release under test installed from
its git ref. Measured to produce the same test results CI produces
(validated end-to-end on 0.5.0-rc.1: every VMaaS suite green — on an
idle, CI-topology host; see the environment-sensitivity note in
`osac-run-e2e`'s CLI reference before trusting green on a loaded
host).

## When to Use

- "Set up a test environment for RC testing"
- "Deploy rc.X / release X on my lab host"
- "I need a CI-like / CI-replica environment"
- "Rebuild / refresh the test cluster"

Not for: long-lived shared deployments (this flow creates disposable
clones), or dev clusters with a different purpose — the `osac-cluster`
skill covers general cluster-tool usage.

## Why the flavor + install flow

CI boots `sno-4-22` (bare OpenShift SNO, no OSAC) and installs OSAC
from a git ref on top. Replicating that on a lab hypervisor gives the
same topology, the same install path, and — measured — the same test
outcomes, including for environment-sensitive tests. In-place reinstalls
over long-lived clusters are **not** equivalent: teardowns leave
cluster-scoped leftovers (CRDs, ClusterRoles) that poison reinstalling
operators (seen as "Orphan object exists" reconcile loops).

## Preflight

1. **Hypervisor access**: `ssh root@<host>` with keys works. Getting
   keys distributed is an org process — a skill can check, not perform.
2. **Capacity**: RAM (the SNO clone needs 64 GiB; check what else runs
   on the host), disk (~60 GiB for the flavor under the cluster-tool
   data path), and no port conflicts on 443/6443 for the cluster-tool
   HAProxy.
3. **Cluster name — collision check (mandatory)**: run
   `cluster-tool list` and pick a name that does not collide with any
   clone already on the host, including teammates' and long-lived
   clusters. The kubeconfig path, API domain and UI route all derive
   from the name. Never destroy an existing clone without identifying
   it to the user and getting explicit confirmation.
4. **Pull secret**: a registry pull secret for the `boot --pull-secret`
   step. Lab hosts often keep one in the cluster deploy directory.
5. **cluster-tool**: cloned on the host and connected in local mode.
   The `osac-cluster` skill covers its installation and general use;
   RHEL 8 hosts need `python3.8` explicitly.
6. **Flavor presence**: check for the flavor locally before planning
   any download — on the host's cluster-tool data path first, then
   sibling lab hosts (lab-side transfer, no credentials), and only
   then a quay pull (private repo, needs `osac-project` org access).
   The sourcing order and integrity checks are in
   [references/deploy.md](references/deploy.md).
7. **The release to install**: unless the user pinned one, use the
   latest RC: `git ls-remote --tags origin 'osac/v*-rc*' | sort -V |
   tail -1`. Confirm the choice with the user before the ~45-minute
   install.
8. **AAP license** (`license.zip`) placed at
   `osac-installer/values/vmaas-ci/license.zip` in the checkout — the
   AAP bootstrap requires it. Check its validity: subscription
   manifests expire (the active one expires 2027-01-01) and an expired
   license degrades AAP after install; obtain the replacement from the
   subscription console and swap the file first.

Read [references/deploy.md](references/deploy.md) for the boot and
install steps and [references/rebuild.md](references/rebuild.md) for
rebuilding and the known deviations.

## The flow in brief

1. `cluster-tool boot --flavor sno-4-22 --name <non-colliding-name>
   --pull-secret ...` (invoked as `python3 cluster-tool` — `python3.8`
   on RHEL 8 hosts) — ~5 minutes to `Cluster "<name>" ready!` (its
   readiness gate covers cluster health and all OpenShift operators).
2. Install the release under test (latest RC unless pinned) from its
   git ref with `osac-installer` — `make install PLATFORM=openshift
   PROFILE=vmaas-ci NS=osac` with the new cluster's kubeconfig
   (~30–45 min including AAP bootstrap retries).
3. Verify: three helm releases deployed, deployments at the release's
   image tags, AAP bootstrap Complete with its token secret, UI route
   returning 200.

The cluster is then ready for `osac-run-e2e`. Rebuild (destroy +
boot + install) between test campaigns keeps the environment
equivalent to a fresh CI run.

## What this skill does NOT do

- Run tests (`osac-run-e2e`) or publish results (`osac-test-evidence`).
- Touch other clusters on the host — long-lived or teammate-owned
  clusters coexist and stay untouched.
- Install a flavor that carries OSAC preinstalled (the registry
  currently offers none); the install step is what makes this a
  release-accurate replica.
