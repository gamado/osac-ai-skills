# No-MCP fallback — filesystem evidence + copy-paste for the sheet

Use when the user has no Google Workspace integration and does not want
to set it up. The evidence stays just as complete; only the sharing is
manual.

## 1. Write the same structure to the filesystem

Mirror the standard layout on a host or directory the user controls:

```
<evidence-root>/OSAC QE evidence/<release>/VM-XX/{CLI,UI}/
```

with the same artifact set and naming as the direct path (junit XML,
raw log, optional summary; trim huge logs). If the artifacts already
live on the test host (e.g. `~/evidence/<release>/VM-XX/...`), that
directory **is** the evidence store — leave it in place, do not copy
it around.

## 2. Produce a copy-paste block for the sheet

Generate a small text block per scenario row and hand it to the user to
paste into the tracker manually. Include exactly what the direct path
would have written:

```
VM-06 (row 7)
  Artifacts cell (V7):
    https://drive.google.com/drive/folders/<folder-id>     <- or the
    host path if the directory is not on Drive
  Reference cell (W7):
    CLI: 17/17 Passed
    UI: 14/14 Passed
```

Formatting notes to pass along: the Reference cell is two lines
(Shift+Enter between them); green text for passing lines is the team
convention; if the Artifacts cell already has a teammate's link, add a
new line rather than replacing.

## 3. Optional: setting up the integration later

If the user changes their mind, the one-time setup is:

1. Google Cloud Console (their account): create a project, enable the
   Google Drive / Docs / Sheets APIs, configure the OAuth consent
   screen (External; add their own address as test user), create an
   OAuth client of type **Desktop app**.
2. Save the client JSON locally (e.g.
   `~/.config/workspace-mcp/client_secret.json`, mode 600 — never in a
   git repo).
3. Register the MCP server with the coding agent, pointing at the
   client secret, scoped to Drive/Docs/Sheets.
4. First use opens a browser consent — sign in with the work account.

Corporate accounts may restrict personal OAuth apps; if consent is
blocked, the filesystem fallback remains the answer.

## When to prefer the fallback even with MCP available

- The run is exploratory and not destined for the tracker.
- The user explicitly wants to review before anything leaves their
  machine.
- Permission layers block the Drive operations and the user does not
  want to grant them.
