# UI (Playwright) suites in containers

**Read this before running UI flows.** The method below runs the
`osac-ui` Playwright suites inside the official Playwright container —
no host-installed Node or Chromium — validated end-to-end against a
CI-replica deployment.

## Image selection (version matching is mandatory)

Use the official image **matching the repo's `@playwright/test` version**
(check `osac-ui/apps/playwright/package.json`):

```
mcr.microsoft.com/playwright:v<version>-noble
```

The image bundles Chromium and OS dependencies for exactly that
Playwright version; a mismatch fails with "Executable doesn't exist".
The current repo pins `1.64.0` → `mcr.microsoft.com/playwright:v1.64.0-noble`.

## One-time preparation (per host and checkout)

- Pull the image.
- The checkout needs `node_modules`: run
  `npm install -g pnpm@10 && pnpm install --frozen-lockfile` inside the
  container against the mounted `osac-ui` once. The linux-x64
  node_modules are then reused by every later run (mount them; do not
  reinstall).

## The invocation

Adapt this shape (proven wrapper):

```bash
podman run --rm --network host \
  -v <osac-checkout>:/osac:z \
  -v /etc/resolv.conf:/etc/resolv.conf:ro \
  -v <osac-cli>:/usr/local/bin/osac-cli:ro,z \
  -v <private-cli-config-dir>:/cli-private:z \
  -v <shared-state-dir>:/tmp:z \
  -v <evidence-dir>:/results:z \
  -e OSAC_UI_BASE_URL=https://osac-ui-osac.apps.<cluster-domain> \
  -e OSAC_ADMIN_USERNAME=admin -e OSAC_ADMIN_PASSWORD=<admin-password> \
  -e OSAC_E2E_TENANT_BOOTSTRAP_CONFIG=/cli-private \
  -e OSAC_CLI_PATH=/usr/local/bin/osac-cli \
  -e OSAC_ALLOW_ROOT_E2E=true \
  -e PLAYWRIGHT_JUNIT_OUTPUT_NAME=/results/<name>.xml \
  -w /osac/osac-ui mcr.microsoft.com/playwright:v<version>-noble \
  bash -c 'npm install -g pnpm@10 >/dev/null 2>&1; exec bash apps/e2e-tests/run_scripts/run-ui-e2e.sh \
    --osac-ui-dir=/osac/osac-ui --tag=<flow> --instance=<N> \
    --admin-user=admin --admin-password="$OSAC_ADMIN_PASSWORD" \
    --allow-root-e2e --ignore-tls --reporter=line,junit'
```

The suite's own scripts (`prepare-setup-for-ui-run.sh`,
`run-ui-e2e.sh`) run unchanged inside the container; pnpm is installed
at container start and reuses the checkout's node_modules.

Notes on the invocation:

- **`OSAC_ALLOW_ROOT_E2E=true`** lets credentialed tests run as root —
  the suite refuses root otherwise (designed for shared machines).
- **Password hygiene**: the proven runs passed
  `OSAC_ADMIN_PASSWORD` via `-e`, which exposes it in shell history
  and `podman inspect` on shared hosts. Prefer writing it to a
  mode-600 env file at runtime and passing `--env-file <file>`
  (delete the file after); either way, never log it.

## The private CLI session (concrete procedure)

Before each UI run, re-login the bootstrap session fresh — this is
the most failure-prone step, so do it exactly:

```bash
PASS=$(kubectl -n keycloak get secret keycloak-admin-credentials \
  -o jsonpath='{.data.default-user-password}' | base64 -d)
printf '%s' "$PASS" > /tmp/pwf; chmod 600 /tmp/pwf
rm -rf <private-cli-config-dir> && mkdir -p <private-cli-config-dir> \
  && chmod 700 <private-cli-config-dir>
OSAC_CONFIG=<private-cli-config-dir> <osac-cli> login \
  https://fulfillment-api-osac.apps.<cluster-domain> \
  --flow=password --user=admin --password-file=/tmp/pwf --insecure
rm -f /tmp/pwf
OSAC_CONFIG=<private-cli-config-dir> <osac-cli> whoami   # must succeed
```

The realm user is `admin`; on dev-fixture deployments its password is
the `default-user-password` key of the `keycloak-admin-credentials`
secret in the `keycloak` namespace (read at runtime, never logged).
The session directory is what gets mounted read-write at
`/cli-private`.

## Gotchas (each cost a failed run)

1. **DNS**: mount `/etc/resolv.conf:ro` — same loopback-dnsmasq
   replacement as the pytest runner (see [cli-runner.md](cli-runner.md)).
2. **Bootstrap config session**: `OSAC_E2E_TENANT_BOOTSTRAP_CONFIG`
   (required on current releases after OSAC-7969/8018) points at an
   authenticated private CLI session whose tokens refresh at use time —
   mount it **read-write** and **re-login it fresh before each run**,
   otherwise tenant-creating flows fail with "Could not read the test
   tenant credentials". The realm user is `admin`; on dev-fixture
   deployments its password is the `default-user-password` key of the
   `keycloak-admin-credentials` secret in the `keycloak` namespace
   (read it at runtime; never hard-code or log it).
3. **`OSAC_UI_BASE_URL` explicitly**: the container has no `oc`, so the
   script's route auto-discovery is skipped.
4. **Fresh `--instance` index per tenant-creating attempt**: deleted
   tenant names are tombstoned ("tenant name is reserved by a previous
   deleted tenant" → HTTP 400). Increment the index on every retry.
5. **`/tmp` state sharing**: `create_vm` writes a run-state file that
   `delete_vm` reads; with one `--rm` container per flow that state is
   lost. Mount the **same host directory as `/tmp` in both containers**.
6. **node_modules must exist** (see preparation) — otherwise
   "Playwright is not prepared".
7. **Judge by junit counts**, not exit codes; run flows sequentially;
   nohup + markers + watchers for long flows.

## Flow tags (per the suite's own `--help`)

- `full_instance_type`, `full_disk_image`, `full_storage-tier`,
  `full_tenant`, `full_catalog` — infrastructure lifecycles (no tenant
  creation; pass without the bootstrap config).
- `create_vm` / `delete_vm` / `full_vm` — VM lifecycle (tenant-creating;
  create leaves the VM for delete; `full_` variants add teardown).
- `vmaas_resize`, `full_vm_power`, `vmaas_full_happy_basic`,
  `vmaas_all` — composite flows.

## What has no UI tests

Console access (VNC/serial from the browser), VM-form validation, and
the SSH-key picker have no Playwright specs today — report `UI: N/A`
for scenario rows whose UI part is one of those, do not invent runs.
