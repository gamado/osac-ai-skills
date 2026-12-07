# Direct path — Google Workspace MCP (Drive + Sheets)

Use when the user has the Google Workspace MCP integration available.
It provides Drive tools (list/create/import/update, permissions) and
Sheets tools (read/modify values, formatting) authorized as the user.

## One-time setup per user (if not done yet)

1. Create the evidence tree in the user's own Drive:
   `OSAC QE evidence/<release>/VM-XX/{CLI,UI}/` per scenario row being
   worked.
2. Share the root directory with the team: Share → General access →
   "Anyone at Red Hat with the link — Viewer". Permissions on the root
   cascade; verify once with a permissions read on a child directory.
   Each user's tree is their own — teammates link theirs separately.

## Publishing a run

1. Pull the artifacts from the test host to the local machine
   (`scp`/`rsync` over the same SSH access used for the runs; hop
   through an intermediate host if the test host is only reachable
   that way).
2. Import per the conventions:
   - junit XML → document named `<artifact>_junit`
   - raw log → document named `<artifact>_raw-log` (trim if huge)
   - optional summary → markdown document
3. Place each in the matching `VM-XX/{CLI,UI}/` directory.
4. Update the tracker's Artifacts and Reference cells for the row
   (see the safety rules in the skill's SKILL.md):
   - Artifacts: `=HYPERLINK("<directory-url>","artifacts")` via
     USER_ENTERED — or append a second line if a teammate's link is
     already there (a cell holds one formula; in that case write both
     URLs as plain-text lines, teammate's first).
   - Reference: the `CLI: X/X Passed\nUI: ...` format via USER_ENTERED,
     then text color and wrap for the range.
5. Read back every written cell to verify persistence.

## Permissions hygiene

- Granting link-sharing on Drive directories is a permission-widening
  action: some agent permission layers will block it on purpose. If
  blocked, hand the user the two-click UI step instead of working
  around it.
- Reading secrets (e.g. the Keycloak admin password for test runs) is
  fine at runtime; never write them into evidence or the sheet.
