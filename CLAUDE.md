# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Project XML Sync is a REDCap External Module (repo `CCTC-team/project_xml_sync`, EM framework 16, namespace
`CCTC\ProjectXmlSyncModule`). It compares a live project with a Project XML exported from another server and applies
the ticked differences. Workspace-wide rules (git, PRs, CI hazards, local Cypress) are in the CLAUDE.md files higher
up the tree. This file covers only this module.

- [README.md](README.md): what the module does, from the user's side, and what it deliberately does not apply.
- [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md): parser output shape, natural keys, gates, and how each component is
  applied. Keep it in step with behaviour changes.
- `AIPlans/InProgress/`: the work plan, with design decisions and REDCap core references (gitignored, local only).

## Commands

There is no build step and no linter. `modules/` is bind-mounted into the `CCTC_REDCap_Docker` container, so a saved
edit is live straight away.

Cypress features reset the shared DB, so ask before running them locally. To run one:

```sh
cd ../../../redcap_cypress
npm run test:local -- --spec "../redcap_source/modules/project_xml_sync_v1.0.0/automated_tests/E.130.800 - Apply changes to a production project.feature"
```

For the security scan, use the `bin/scan` command in the workspace CLAUDE.md with `<dir>` = `project_xml_sync_v1.0.0`.

## Architecture

`index.php` (upload and review) and `apply.php` (POST) both call `ProjectXmlSyncModule::buildDiff()`:

```
uploaded XML (edoc) ─ OdmDesignParser::parse ──┐
                                               ├─ DesignDiff::compute ─ items ─ Applier::run
live project ─ ProdSnapshot::build (exports    ┘
               its own XML, same parser)
```

- **Never call core `ODM::parseOdm()`.** It parses and commits in one pass, and on an existing project it deletes arms
  and events and inserts duplicates. `OdmDesignParser` exists to read the XML without side effects.
- **Both sides go through the same export and parser**, so a difference is a real design difference. Anything that
  changes the parsed shape must work for both. With an open draft, `ProdSnapshot` exports the drafted fields and
  instruments instead of the live ones.
- **Match by natural key, never by database id**, because ids differ between servers. Blank or duplicate keys become
  `manual` items. Event, survey, DAG and attachment references are translated to this project's ids on apply.
- **`DesignDiff` holds the configuration**: `Components` (labels *and* apply order), `tableDefs()` (key, ignored
  columns, primary key), and the `EventColumns` / `SurveyColumns` / `FileColumns` / `RequiredRight` maps.
  `ProdSnapshot` and `Applier` read these too, so a new table-backed component starts there.
- **All restrictions are in `DesignDiff`** (`applyGates()` and the removal checks), as an item's `blocked` reason.
  `apply.php` recomputes the diff and applies only submitted ids that still exist and are not blocked. Item ids are a
  hash of component and key; values never come from the browser.
- **`Applier` runs each component in its own transaction.** One failure rolls back that component only. `fields`,
  `forms` and `order` are one component here: a single data-dictionary save. `new \Project($pid, true)` calls that look
  redundant refresh REDCap's project cache so that later steps see earlier changes.
- **In production, fields and instruments go to Draft Mode, everything else is applied live.** Items that need a
  drafted instrument stay blocked (`approval`) until the draft is approved. The user then re-opens the page, which
  still has the stored XML, and applies them in a second pass.
- **Removals are never ticked by default.** Alerts and ASIs are deactivated, not deleted; surveys are never deleted.
- **State** is two project settings that are not in `config.json`: `last-upload` and `run-history` (last 50 runs).
  There are no module tables. `disableUserBasedSettingPermissions()` lets Design users write them, so every page must
  check `userCanUse()` itself.
- Pages have no namespace on purpose (they need REDCap's root classes). HTML is built and escaped in `Rendering.php`.
- Core features that vary by REDCap version are checked with `method_exists` / `ProdSnapshot::tableExists`.

## Tests and CI

- Feature IDs are `E.130.<n>` (steps of 100). Each feature's title must match its line in
  `automated_tests/urs/User Requirement Specification.spec`.
- The module has no step definitions of its own; features use rctf steps only. `fixtures/...` paths in a feature
  resolve to this module's `automated_tests/fixtures/`, not redcap_cypress's, so every fixture must be committed here.
- `E130_base.xml` creates the project and `E130_amended.xml` is the upload that changes it. `E.130.900` uses them the
  other way round to produce removals.
- Before a step clicks "Apply selected changes", wait 2 seconds (REDCap drops a form submit until it has added its CSRF
  token) and make sure the list of differences is on screen. Otherwise rctf can match the same words in the page's
  introduction and click "Remove".
- CI ([.github/workflows/cypress-tests.yml](.github/workflows/cypress-tests.yml)) runs on push to `main` or on
  dispatch, not on PRs, and publishes the report under `EM_VERSION`. The version also appears in `EM_MODULE`, the
  folder name and the feature files; use the `em-patch-bump` skill to change it.
