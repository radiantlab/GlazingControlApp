# Risks

The one risk register for the DIAL Control Center. It covers business,
technical, and team risks, and every external prerequisite the work waits on.
Update it between checkpoints by re-ranking risks, reviewing prerequisites,
and recording completed mitigations and new risks.

- **Last updated** 2026-12-06.
- **Rank** 1 is the most urgent. Irreplaceable research data loss takes
  priority. The remaining risks are ranked by likelihood times impact, with
  ties broken by how hard the damage is to undo.
- **Likelihood and impact** High (3), Medium (2), or Low (1).
- **Risk IDs** R1–R9 retain the Checkpoint 1 numbering used in other docs.

## Risk Register

| Rank | Risk | Type | Likelihood | Impact | Owner | Mitigation | Status |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | R1. A failed or corrupt production `audit.db` could lose research history that cannot be recreated (ADR 0004). Recovery from a trailer backup remains unverified. | Technical | Medium | High | Dominic Maluski | Confirm the backup worker writes backups on the trailer. Restore one to a separate scratch location, run `PRAGMA integrity_check`, and verify expected sensor readings and audit entries ([requirements item 1](requirements.md#1-database-backups-and-data-ingestion)). | Open. The backup worker has a consistent-copy test. The trailer restore still needs verification. |
| 2 | R2. Some tint requests to Halio can be lost without an error, and reported on/off behavior at intermediate levels can leave a study under the wrong glazing state. | Technical | High | High | Ian Eddy | Reproduce dropped requests and verify the physical and reported tint at 0, 25, 50, 75, and 100. Account for at least 50 on-site commands as applied or visibly failed. Verify that failures appear in the HMI and audit log ([requirements item 3](requirements.md#3-troubleshoot-halio)). | Partially mitigated. [PR #129](https://github.com/radiantlab/GlazingControlApp/pull/129) added Halio failure reporting in `/health` and the HMI, with mocked outage and recovery tests. Physical tint and command outcomes remain open. |
| 3 | R3. The system can detect stale readings, but researchers still lack a verified record of when each sensor dropout began and ended. Gaps in study data can be difficult to interpret. | Technical | Medium | High | Zane Brainard | Report connected, stale, or failed per instrument and record dropouts with start and end times. Simulate a disconnect and recovery and verify that the interval is stored (requirements item 2). | Partially mitigated. Polling errors and stale agent readings are reported. Per-instrument dropout intervals remain open. |
| 4 | R4. Work on the trailer needs on-site access with the partner, which the team gets only occasionally, so verification and migrations can slip by weeks. | Business | High | Medium | Ian Eddy | Batch on-site checks into scheduled visits, use the [on-site checklist](on_site_sensor_checklist.md), and coordinate access early with Zane (see External Prerequisites). Record the running build and test results. | Open. The team reported real tint changes and sensor readings on November 19, 2026. The running build and remaining hardware checks still need verification. |
| 5 | R5. Metric names and units are chosen per driver, and renaming them after studies record data means migrating historical rows. | Technical | Medium | Medium | Calvin Grabowski | Decide RFC-0006 before more instruments or study data are added. If a migration is needed, exercise it against sample historical data and check the resulting exports. | Open. RFC-0006 is proposed. |
| 6 | R7. A double-click launcher exists, but a researcher still needs to verify that it reliably starts the application and the Windows Sensor Agent when required on the trailer PC. | Business | Medium | Medium | Dominic Maluski | Test the launcher from a stopped system with a researcher. Confirm that the HMI opens and receives a fresh reading from an external instrument. Track Sensor Agent startup in [#123](https://github.com/radiantlab/GlazingControlApp/issues/123) and the operator guide in [#124](https://github.com/radiantlab/GlazingControlApp/issues/124). | In progress. The desktop launcher exists and a cold start on the trailer is still pending. |
| 7 | R8. Knowledge of the trailer setup sits with a few people, and team members leave at the end of the year. | Team | Medium | Medium | Zane Brainard | Keep setup and decisions in the repository (`DEV-SETUP.md`, ADRs, and this register). Have another team member follow the setup instructions and record any gaps before handoff. | Ongoing. |
| 8 | R6. Routines run user-written Python from the HMI as subprocesses. A faulty routine can stall the service or command the glazing unexpectedly. | Technical | Low | High | Ian Eddy | Keep the service LAN-only (ADR 0005). Test routine start, stop, and failure with simulators. Verify that the service remains responsive after a routine fails. | Open. Routine lifecycle coverage is still needed. |
| 9 | R9. Regressions in the HMI and operator scripts can merge unnoticed if lint and the PowerShell tests are skipped or their failures do not block merging. | Technical | Medium | Low | Calvin Grabowski | Run Biome and both Pester suites (`scripts/tests`, `scripts/sensors/tests`) in CI (#59, #91, #96). Review PowerShell results on script PRs until a repository administrator confirms the check is required. | Partially mitigated. The CI checks run. Required-check enforcement for `powershell-tests` remains open. |

## External Prerequisites

Approvals, accounts, and reviews the work waits on, with who asked and when.
The named follow-up owner records the requester and date when the request is sent
or the original record is found.

| Prerequisite | Needed for | Asked by or follow-up owner | Asked of | Date asked | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Agreement on the Windows trailer PC as the production target | Checkpoint 2 walking skeleton | Dominic Maluski, recorded at Checkpoint 1 | Clotilde Pierson, project partner | Original request date unrecorded | Approved 2026-10-22, as recorded in [design.md](design.md#production-target). |
| Docker Desktop license covers the trailer's use | ADR 0007 and the Windows launcher | Dominic Maluski, follow-up owner | Trailer PC owner or OSU licensing contact | Request date unrecorded | Open. Dominic will confirm coverage and record the request details. |
| Partner decision on remote access and permission to install Tailscale if needed | Requirements item 6 | Ian Eddy, follow-up owner | Clotilde Pierson, project partner | No Tailscale installation request recorded | The December 3 planning notes report AnyDesk access. Confirm whether it meets the need before asking to install Tailscale. |
| On-site visit to verify backups, sensors, Halio control, and startup | R1–R4, R7, and deployment evidence | Zane Brainard, Checkpoint 1 visit contact | Clotilde Pierson, project partner | Follow-up request date unrecorded | Earlier sponsor testing is documented. December 3 planning notes call for a scheduling poll. Follow-up access and scope still need confirmation. |
| Confirm whether a Halio gateway update is needed and when it can be tested | R2 and requirements item 3 | Ian Eddy, follow-up owner | Jason, glazing gateway contact | Request date unrecorded | Open. The December 3 planning notes identify the follow-up. |
| Add `powershell-tests` as a required check in ruleset 24736232 | R9 and [#59](https://github.com/radiantlab/GlazingControlApp/issues/59) | Calvin Grabowski | Repository administrator | 2026-10-28 ([PR #91](https://github.com/radiantlab/GlazingControlApp/pull/91) records the request) | PR #91 merged and PowerShell tests run in CI. Confirm the ruleset requires the check on `main`. |
| Partner confirmation of measurement accuracy and calibration for a direct sensor connection | [Requirements constraints](requirements.md#constraints) | Zane Brainard, follow-up owner | Clotilde Pierson, project partner | No request recorded | Required if the team proposes bypassing vendor software for sensor acquisition. |

## Staging and Rollback Plan

**Where changes are exercised before they reach users.**

1. **CI on every pull request** (in place). Backend tests, frontend checks, and
   Docker checks must pass before a reviewed squash merge to `main`. For schema,
   migration, access-control, or deployment changes, include the verification
   steps and rollback path in the PR for the reviewer to check.
2. **Development stack with simulators** (in place). Exercise the changed
   workflow locally against the panel and sensor simulators with a separate
   development database. Use sample data to exercise schema and migration changes.
3. **Trailer check before operators use a build** (Dominic Maluski, proposed
   2027-01-15, pending partner access). Record the known-good commit and running
   image ID and take a pre-update backup. Start the candidate with the lifecycle
   script, inspect `/health`, and run the [on-site checklist](on_site_sensor_checklist.md).
   Confirm real tint control and that at least one instrument saves a fresh reading.
   Record the candidate commit, image ID, and observed results before handing it to operators.

**How a bad change is undone.**

1. **Code** (in place). Revert the squash-merged commit through a pull request.
   Run the same checks and obtain review before merging the revert to `main`.
2. **Trailer deployment** (Dominic Maluski, proposed rehearsal 2027-01-15,
   pending partner access). If startup or the on-site checks fail, stop the
   candidate, check out the recorded known-good commit, and rebuild and start
   it with `./scripts/Invoke-ControlCenter.ps1 -Action Start -Build`. Check the
   running image and `/health`, then repeat the affected on-site checks before
   returning the system to operators.
3. **Data** (Dominic Maluski, proposed restore rehearsal 2027-01-22, pending
   partner access). First prove the restore on a scratch copy (R1). For production
   recovery, stop the service, preserve the current `audit.db` and any journal,
   and restore a verified copy from `SVC_DB_BACKUP_DIR` using the
   [database backup procedure](../svc/README.md#database-backups). Check SQLite
   integrity and expected study records before restarting, then verify that new
   readings are stored.
