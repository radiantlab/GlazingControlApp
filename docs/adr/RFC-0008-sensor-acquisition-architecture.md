# RFC: DIAL Sensor Acquisition Architecture

- **Author:** Zane Brainard
- **Date:** 2026-11-22
- **Status:** Proposed
- **Decision Date:** TBD
- **Deciders:** TBD
- **Superseded By:** —

## Problem and Context

Oregon State University's Daylighting Innovation and Analysis Lab (DIAL) is a
mobile research trailer. Researchers adjust its electrochromic glass to simulate
different lighting conditions and measure how sunlight affects indoor
environments. The previous capstone team built the control application with
FastAPI, React, and SQLite. This year's team aims to let researchers record
measurements for multiple days without someone monitoring the application [1].

The FastAPI application reads the EKO solar station over the local network and
ingests the capture file written by LiVal, the software for the JETI
spectroradiometer. The native Windows Sensor Agent reads devices that require
Windows COM ports, such as the T-10A illuminance meter and JETI when configured
for direct serial acquisition. The Linux container cannot open those ports.
The agent forwards its readings to FastAPI for storage in SQLite [2][3].

A silent failure can leave a gap during the part of a study that matters most.
For example, missing daytime solar readings make it harder to determine whether
a change in indoor light came from the programmed tint or changing sunlight.
The Compose health check can report the container as healthy while the
`/health` response identifies a degraded sensor. An HTTP 200 confirms that
the API responded. Researchers also need to see which instrument stopped
reporting and when the gap began and ended [4][5][7].

## Options Considered

### Option A — Keep the current system

FastAPI continues to read EKO measurements and JETI files, and the Windows
Sensor Agent continues to handle serial devices. The team can spend development
time on startup, glazing control, and other research priorities. This option
leaves the current monitoring and recovery behavior in place. It is viable if
testing shows the existing system can detect failures, preserve readings, and
recover within the study's limits [2][3][4].

### Option B — Improve monitoring and recovery in the current system

Keep instrument ownership as it is and build on existing error reporting. Show
researchers which instrument stopped reporting, record the start and end of each
outage, and verify automatic recovery from temporary failures. This takes
development and testing time while keeping the same processes to deploy.
Embedded collection still pauses if FastAPI stops [3][5].

### Option C — Create a separate acquisition service

Move EKO polling and JETI file ingestion to a new process. Keep serial devices
on the Windows Sensor Agent. The new service would save observations locally
during an API outage and deliver them when FastAPI returns. This isolates EKO
and JETI collection from the API and the Windows agent, while adding a service
to install, start, and monitor. All processes would still share the trailer
computer and its failure modes [2][6].

### Option D — Expand the Windows Sensor Agent

Move EKO polling and JETI file ingestion to the existing Windows Sensor Agent.
The agent already has clients for these transports and a durable outbox for
readings awaiting delivery. This reuses an existing process and buffering
mechanism. The team would still need to verify file access, startup, delivery
after a restart, and behavior with physical instruments. An agent failure would
affect more instruments than it does today [2][6].

## Technical Tradeoffs

The current sensor manager polls instruments on separate worker threads, catches
polling errors, and reports stale readings. Those workers share the FastAPI
process, so an application exit stops embedded collection. Options C and D
would let those instruments continue collecting during an API outage if their
acquisition process, instrument connections, and local storage remain available
[2][3].

Docker's restart policy can bring the container back after an unexpected exit.
A single failed sensor needs its own status and recovery path so healthy
instruments can keep recording. PR #78 reported five consecutive healthy checks
in development. PR #109 added a separate CI startup check with simulated
hardware. Those checks establish startup and API availability. Response to a
physical instrument failure still needs verification. PR #103 added sensor
errors and reading age to the interface, giving Option B a place to build
[4][5][7][8][9][11].

For Options C and D, FastAPI would remain the sole writer to production
`audit.db`. A separate acquisition process would buffer readings locally and use
the existing authenticated, idempotent ingestion endpoint. Tests would need to
verify that the backlog survives a process restart, reaches the database in the
agreed time, and creates no missing or duplicate observations. If the team
adopts either option, update ADR 0002 to record the new instrument ownership
[2][6].

## Recommendation and Verification Plan

Start with **Option B**. Improve failure detection, outage records, recovery,
and the status display before changing which process owns an instrument. Run a
**24-hour simulator test** followed by a **72-hour trailer trial** to evaluate
multi-day, unattended recording. The thresholds below are proposed for team and
partner review. The trials are planned.

Use two simulated instruments at five-second sampling intervals, a 30-second
stale threshold, and five-second HMI status refreshes. Use bounded polling
timeouts. Interrupt one simulated instrument at a time and repeat each failure
scenario three times. For the trailer trial, use the instruments' normal
sampling intervals. Agree with the partner on per-instrument limits for gaps,
detection, and recovery before the trial. Run planned interruptions outside
active studies.

| Check | Proposed pass condition |
| --- | --- |
| Simulator baseline | Both sensors record throughout the 24-hour run outside deliberate interruptions. The saved observations match the expected timestamps with zero unexplained gaps or duplicates. |
| One sensor stops producing data | For a silent failure, `/health` names the affected sensor as stale by the first completed poll at or after 30 seconds from its last reading. A reported polling error can appear sooner. The HMI identifies the same sensor on the next status refresh. The unaffected sensor has zero missing expected observations. |
| Docker and sensor health | Observe Docker, `/health`, and the HMI during the same sensor outage. The container stays healthy and `/health` returns HTTP 200 while the response body and HMI both identify the degraded instrument. |
| Sensor reconnects | In the simulator, new readings resume within two scheduled polls of reconnection without an operator restart. The HMI clears the warning on the next refresh after recovery. The outage record includes start and end timestamps, and the affected sensor has a gap only within the recorded outage and recovery window. |
| API restarts | Record the time the API is unavailable and each sensor's acquisition gap. Existing readings remain in `audit.db` and recording resumes automatically. Any replayed readings appear once. Compare the measured acquisition gaps against the agreed limits. |
| Trailer runs offline | During the 72-hour trial, disconnect campus internet while leaving the local instrument network connected. Local recording continues within the agreed sampling limits. A controlled instrument outage is visible, unaffected instruments keep recording, and the affected instrument recovers within its agreed limit. |

Record the Git revision, environment, sensor settings, failure and recovery
timestamps, and expected sample cadence. Compare the stored observations with
the simulator's expected output or the trailer instruments' expected sample
windows. Record deliberate outages separately from unexpected gaps. Keep raw
trailer readings and private configuration out of public evidence [10].

Reopen Options C and D if an embedded sensor failure makes FastAPI unavailable
or causes a healthy instrument to lose readings in at least two of three
reproductions. Also reopen them if an API outage causes an acquisition gap that
exceeds a study's agreed limit. If only the warning or outage record is wrong
and collection stays within the limits, fix monitoring and repeat the check
under Option B.

## Constraints

- Keep a native Windows acquisition process for instruments that require COM
  ports. Collection and storage must work without internet access [1][2].
- Preserve existing SQLite research history and avoid duplicate readings after
  retries or restarts. Keep the existing public API contracts, including the
  ingestion route and its response behavior [2][12].
- Follow the contribution rules for public evidence. Use simulated data in
  public examples and keep raw research readings, credentials, and private
  network details out of shared configuration, issues, PRs, and logs [10].

## Delegation and Validation

I used AI to locate and explain project documentation and sensor code, organize
and revise the RFC, suggest failure checks, and compare revisions with peer
feedback. The proposed test thresholds still need team review.

I verified in development for PR #78 that Docker reported the container as
healthy and that five health checks passed in a row. PR #109 added a separate
simulated startup check in CI. The multi-day trial and failure checks in this
RFC still need to run [8][11].

Before changing acquisition ownership or persistence, the team should review
the trial evidence and verify that a backup can be restored to a separate
location with its readings intact [13].

## Proposed Decision

I recommend **Option B**. Improve and verify sensor monitoring, outage records,
and recovery with the current acquisition split. Record the
team's decision after review. Revisit a separate service or an expanded Windows
Sensor Agent if the verification results meet the criteria above.

## Works Cited

1. “DIAL Control Center: Study Automation and Reliability.” CS46X project overview, course handout (`Project-overview.txt`).
2. Radiant Lab. [ADR 0002: The container owns network sensors and the agent owns COM ports](0002-the-container-owns-network-sensors-and-the-agent-owns-com-ports.md).
3. Radiant Lab. [Sensor manager](../../svc/app/sensors/manager.py).
4. Radiant Lab. [FastAPI routes](../../svc/app/routes.py).
5. Ian Eddy. [PR #103: HMI degradation status](https://github.com/radiantlab/GlazingControlApp/pull/103).
6. Radiant Lab. [Windows Sensor Agent implementation](../../svc/app/sensors/host_agent.py).
7. Radiant Lab. [Production Docker Compose configuration](../../docker-compose.yml).
8. Zane Brainard. [PR #78: Docker health checks](https://github.com/radiantlab/GlazingControlApp/pull/78).
9. Docker. [Start containers automatically](https://docs.docker.com/engine/containers/start-containers-automatically/).
10. Radiant Lab. [Contributing Guide: Secrets and Data](../../CONTRIBUTING.md#secrets-and-data).
11. Zane Brainard. [PR #109: Docker development smoke test](https://github.com/radiantlab/GlazingControlApp/pull/109).
12. Radiant Lab. [Project AI and Agent Guidance](../../AGENTS.md#non-negotiable-constraints).
13. Radiant Lab. [Project risks and rollback plan](../risks.md#staging-and-rollback-plan).

## Revision Log

| Reviewer | Feedback | Decision | Where or why |
| --- | --- | --- | --- |
| Andy Nguyen | Define how long the lab should run unattended. | Changed | Problem and Context describes multi-day recording. |
| Andy Nguyen | Explain what a silent failure costs. | Changed | Problem and Context gives a daytime solar-measurement example. |
| Andy Nguyen | Consider using the existing agent for EKO and JETI. | Changed | Option D uses the existing clients and outbox. Technical Tradeoffs identifies the ADR update. |
| Andy Nguyen | Correct the COM-port inconsistency. | Changed | Problem and Context and Option A distinguish network, file, and serial acquisition. |
| Andy Nguyen | Give the tests pass or fail criteria. | Changed | The verification table specifies timing, recovery, and observation checks. |
| Andy Nguyen | Match the test duration to the unattended goal. | Changed | The plan uses a 24-hour simulator test and a 72-hour trailer trial. |
| Andy Nguyen | Test the Docker and sensor-health mismatch. | Changed | The same outage is checked in Docker, `/health`, and the HMI. |
| Andy Nguyen | Make the trigger for additional isolation measurable. | Changed | The plan uses repeat failures and agreed acquisition-gap limits. |
| Aimee Wong | Explain the consequences of a sensor or application failure. | Changed | Problem and Context describes lost measurements. Technical Tradeoffs explains what happens when FastAPI exits. |
| Aimee Wong | Explain EKO, JETI, COM ports, and the agent. | Changed | Problem and Context defines each in the acquisition split. |
| Aimee Wong | Introduce the Docker health issue earlier. | Changed | Problem and Context explains what the Docker health check measures. |
| Aimee Wong | State the expected result for each test. | Changed | The verification table lists a pass condition for every check. |
| Aimee Wong | Define when to move beyond Option B. | Changed | The plan distinguishes API or acquisition interruptions from monitoring defects. |
| Aimee Wong | Test Docker reporting unhealthy after a sensor stops. | Declined | The sensor outage is tested. The expected result is a healthy container with a degraded sensor shown in the API and HMI. |
| Kristen Winters | Correct spelling and punctuation. | Changed | Edited throughout. |

