# Risks

The one risk register for the DIAL Control Center. It covers business,
technical, and team risks, and every external prerequisite the work waits on.
Update it between checkpoints: re-rank, close what is done, and add what is new.

- **Last updated:** 2026-12-05
- **Rank:** 1 is the most urgent. Ranked by likelihood times impact, with ties
  broken by how hard the damage is to undo.
- **Likelihood and impact:** High, Medium, or Low.

## Risk Register

| Rank | Risk | Type | Likelihood | Impact | Owner | Mitigation | Status |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | Production backups have never been restored, so a failed or corrupt `audit.db` could lose research history that cannot be recreated (ADR 0004). | Technical | Medium | High | Dominic Maluski | Confirm the backup worker runs on the trailer; restore a backup to a scratch location and check its readings (requirements item 1); #83. | Open |
| 2 | Some tint requests to Halio are lost without an error, and tint behaves as on/off instead of 0 to 100, so a study can run under the wrong glazing state. | Technical | High | High | Ian Eddy | Reproduce, find where requests drop, surface every failure in the HMI and audit log, and add tests for Halio being unreachable (requirements item 3). `/health` and the HMI now report an unreachable Halio as a degraded reason (#113). | Open |
| 3 | Sensor dropouts are stored as gaps, not failures, and the EKO has no staleness check, so missing readings can be mistaken for valid data. | Technical | Medium | High | Zane Brainard | Report connected, stale, or failed per instrument and record dropouts with start and end times (requirements item 2). | Open |
| 4 | Work on the trailer happens only during on-site visits (weekly, with the partner every two weeks), so a problem found between visits can wait up to a week for verification. | Business | Medium | Medium | Dominic Maluski | Plan each weekly visit's checks in advance with `docs/on_site_sensor_checklist.md`; save anything needing the partner for the fortnightly meeting. | Open |
| 5 | The trailer PC runs `main` at `cb1839f` (deployed by 2026-11-19, run by the partner on 2026-11-23); later merges, including the Halio health change (#129), are not deployed yet, so the trailer can lag `main`. | Business | Medium | Medium | Dominic Maluski | On the next site visit, pull the latest `main`, restart with the launcher, and record the commit and the `/health` response in an issue. | Open |
| 6 | Metric names and units are chosen per driver, and renaming them after studies record data means migrating historical rows. | Technical | Medium | Medium | Calvin Grabowski | Decide RFC-0006 before more instruments or study data are added. | RFC-0006 Proposed |
| 7 | Routines run user-written Python from the HMI as subprocesses and have no tests, so a bad routine can stall the service or command the glazing unexpectedly. | Technical | Low | High | Zane Brainard | Keep the service LAN-only (ADR 0005); add tests for starting, stopping, and failing routines. | Open |
| 8 | Operators cannot start the system without a terminal, so a missed step leaves the Sensor Agent or the service down during a study. | Business | Medium | Medium | Dominic Maluski | One-click startup and an operator guide (epic #75). Done: lifecycle script (#68), double-click launcher (#110), Docker Desktop start (#108), docs and CI on the lifecycle script (#96). Remaining: Sensor Agent scheduled task (#123) and operator guide (#124). | In progress |
| 9 | Knowledge of the trailer setup sits with a few people, and team members leave at the end of the year. | Team | Medium | Medium | Calvin Grabowski | Keep setup and decisions in the repository (`DEV-SETUP.md`, ADRs, this register), not in chat. | Ongoing |
| 10 | Regressions in the HMI and the operator scripts merge unnoticed if lint and the PowerShell tests are not run. | Technical | Low | Low | Calvin Grabowski | Biome and both Pester suites (`scripts/tests`, `scripts/sensors/tests`) run in CI (#59, #91, #96). `powershell-tests` is not yet a required check (see External Prerequisites). | Mitigated |

## External Prerequisites

Approvals, accounts, and reviews the work waits on, with who asked and when.

| Prerequisite | Needed for | Asked by | Asked of | Date asked | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Agreement on the production target (the trailer PC, see the deployment section of `docs/design.md`) | Repo Checkpoint 1 milestone | Team | Project partner | On or before 2026-10-22 | Agreed 2026-10-22 |
| Docker Desktop licence covers the trailer's use | ADR 0007 | Dominic Maluski | OSU IT | Not asked yet | Docker Desktop was already installed on the trailer PC; licence coverage not yet confirmed |
| Partner approval of the remote-access approach for the trailer PC (AnyDesk in use) | Requirements item 6 | Ian Eddy | Project partner | Not asked yet | RFC in progress |
| On-site access to verify backups, sensors, and Halio control | Risks 1 to 5 | Team | Project partner | Fall 2026 | In place: weekly site visits, partner meetings every two weeks |
| Add `powershell-tests` as a required check in ruleset 24736232 | #59 | Calvin Grabowski | Repository admin | 2026-10-28 (PR #91) | #91 merged; not yet required (the ruleset requires `backend-tests`, `frontend-checks`, `docker-builds`) |

## Staging and Rollback Plan

**Where changes are exercised before they reach users.**

1. **CI on every pull request** (in place): backend tests, frontend checks, and
   Docker builds must pass before a squash merge to `main`.
2. **Development stack with simulators** (in place): every change runs locally
   against the panel and sensor simulators, which need no hardware.
3. **Trailer check before operators use a build** (planned, lands
   date not set yet): on a site visit, start the new build with the
   lifecycle script, run its health check and
   `docs/on_site_sensor_checklist.md`, and only then hand it to operators.

**How a bad change is undone.**

1. **Code** (in place): revert the squash-merged commit on `main` through a
   pull request; each change is one commit, so one revert removes it.
2. **Trailer deployment** (planned, date not set yet): note the
   commit running on the trailer before each update, and roll back by checking
   out that commit and restarting with the lifecycle script.
3. **Data** (planned, date not set yet): restore `audit.db` from
   `SVC_DB_BACKUP_DIR` using the procedure in
   [`svc/README.md`](../svc/README.md#database-backups). This depends on risk 1:
   the restore must be proven on the trailer first.
