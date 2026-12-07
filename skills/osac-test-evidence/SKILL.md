---
name: osac-test-evidence
description: Publish OSAC e2e test results as team-visible evidence — per-user Google Drive directories plus the shared QE tracker sheet — or, when Google Workspace integration is not set up, as a local filesystem layout with copy-paste-ready content for the sheet. Use when the user wants to publish/upload test results, artifacts, or junit reports, update the QE tracker or coverage sheet with run results, or asks where test evidence should go.
metadata:
  version: "0.1.0"
---

# osac-test-evidence — publish test results and update the tracker

Take run artifacts (junit XML, logs, summaries) produced by
`osac-run-e2e` and make them team-visible: in each **user's own**
Google Drive evidence tree, linked from the **shared QE tracker
sheet**. If the user has no Google Workspace integration, fall back to
a local filesystem layout and hand them copy-paste-ready content.

## When to Use

- "Publish / upload the test results" / "put the artifacts on Drive"
- "Update the sheet / tracker with the run results"
- "Where do the test artifacts go?"

## Step 1 — preflight: how is this user publishing?

Check whether the Google Workspace MCP integration is available (an MCP
server providing Drive/Sheets tools, authorized as the user's account).

- **Yes** → follow [references/drive-and-sheet.md](references/drive-and-sheet.md)
  for the direct path.
- **No, and the user does not want to set it up** → follow
  [references/no-mcp-fallback.md](references/no-mcp-fallback.md): write
  the same structure to the local filesystem and produce a copy-paste
  block for the sheet cells. The setup guide for the integration lives
  in the fallback reference too, in case they change their mind later.

Never mix modes silently — ask which the user wants if it is unclear.

## Evidence layout (identical in both modes)

```
<user's evidence root>/OSAC QE evidence/<release>/   e.g. 0.5.0-rc.1/
└── VM-XX/                      one directory per tracker scenario row
    ├── CLI/                    pytest artifacts
    └── UI/                     Playwright artifacts
```

- **Artifact set per run**: junit XML (the results of record), the raw
  console log, and optionally a short summary document. Name artifacts
  `<VM-XX>_<suite>_<environment>_<date>`.
- **Trim multi-megabyte logs** (head + tail + a note where the full log
  remains) — the console suite's per-chunk INFO logging produces 8MB+
  logs.
- **Additive only**: never delete or overwrite existing evidence — other
  people link to it. A corrected rerun gets a fresh name; superseded
  files stay (or are trashed only by the owner, on request).

## Tracker sheet conventions

The shared VMaaS QE tracker maps one row per scenario (VM-XX). The
current cycle's sheet is the **"OSAC-0.5-prerelease-tracker"**
(Scenarios tab):
`https://docs.google.com/spreadsheets/d/1IRUyK--ZEMQ4bz7NlIt-hepwxF2PnO81VRIt7oQEHhM`
— the tracker is per-release-cycle, so if that link is stale, ask the
user for the current one rather than guessing. Two columns carry run
output:

- **Artifacts**: a link to the row's evidence directory. If the cell
  already contains a teammate's link, do not remove it — add another
  line in the same cell.
- **Reference**: run results in the compact format:

  ```
  CLI: <passed>/<total> Passed
  UI: <passed>/<total> Passed
  ```

  (`UI: N/A` when no UI tests exist; note expected skips inline, e.g.
  `CLI: 11/15 Passed (4 skips)`.)

## Sheet safety rules (non-negotiable)

1. **Read every cell before writing it.** Never overwrite non-empty
   cells; teammates actively add links and notes.
2. **Touch only the Artifacts and Reference cells** for rows you are
   reporting on — never Status, Notes, Bugs, or Tested-by (those belong
   to the row's owner).
3. **Write value cells sequentially, one at a time**, and read back to
   verify — parallel writes to the same sheet have silently lost
   updates.
4. **Never print secrets** (admin passwords, tokens) into evidence,
   logs, or the sheet.

## What this skill does NOT do

- Run tests (`osac-run-e2e`) or deploy environments (`osac-test-env`).
- Decide pass/fail — it reports junit counts as measured.
- Change a row's Status; that is the row owner's call.
