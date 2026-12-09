# Rebuild and known deviations

## Rebuild (fresh environment per campaign)

**Before destroying anything**: run `cluster-tool list`, identify the
exact clone to destroy, confirm with the user that it is the
disposable test clone (never a teammate's or long-lived cluster — same
name does not mean same owner), and only then:

```bash
cd <cluster-tool-dir>
python3 cluster-tool destroy <name>
python3 cluster-tool boot --flavor sno-4-22 --name <name> \
  --pull-secret <pull-secret-path>
# then the install steps from deploy.md
```

If the target name collides with a cluster that must survive, boot the
new clone under a different name instead of destroying.

A fresh clone + fresh install is the state CI starts every run from;
measured, it is what makes environment-sensitive tests behave as they
do in CI. Prefer a rebuild over in-place cleanup attempts.

**End of campaign**: when testing on an environment is done, destroy
the clone (same confirmation rules as above) — it frees ~64 GiB RAM
and the flavor stays on the host for the next boot. Do not leave
disposable clones running indefinitely on shared hosts.

## Known deviations and their fixes

- **RHEL 8 hosts**: the default `python3` is too old for cluster-tool —
  use `python3.8` explicitly for every cluster-tool invocation.
- **Stale host keys**: after reimaging or re-addressing lab hosts, an
  old entry in `~/.ssh/known_hosts` makes every transfer fail with a
  host-key error that looks like a flaky link. Fix with
  `ssh-keygen -R <host>` and reconnect with `accept-new`.
- **No quay login on the host** (root's podman auth is ephemeral or was
  wiped): either the user runs a one-time `podman login quay.io`, or
  transfer the flavor **lab-side** from a host that has it (the
  preferred sourcing order's step 2 — see
  [deploy.md](deploy.md)#flavor-sourcing):
  `rsync -a --partial --append-verify` of the flavor directory under the
  cluster-tool data path, then sha256-verify against the source and
  copy the flavor's entry into the host's cluster-tool `state.json` if
  it has none. Lab-side transfers of tens of GiB finish in minutes.
- **In-place reinstall poisoning** (why rebuild instead): uninstalling
  OSAC leaves cluster-scoped CNV leftovers (CRDs, ClusterRoles) that
  make a freshly installed migration operator refuse to reconcile its
  CR ("Orphan object exists", once per second, forever), so the
  HyperConverged never becomes Available and the installer's
  configure job times out. If a host is already in this state, the
  reliable recovery is a full cluster rebuild — not more cleanup.
- **Tombstoned tenants survive rebuilds only by being new**: a fresh
  clone starts with no e2e tenants; that is part of why it behaves
  like CI.

## Coexistence rules

- One SNO clone (64 GiB) fits alongside a 3-node cluster on a 250 GiB
  host; check `free -g` and `ss -ltnp` for 443/6443 conflicts first.
- Never touch clusters you do not own on the host — their half-finished
  installs and broken states are their owners' business.
