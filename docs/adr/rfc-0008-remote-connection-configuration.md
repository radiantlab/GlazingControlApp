# RFC: DIAL Control Center Remote Access

| Field | Value |
| :--- | :--- |
| Author | Ian Eddy |
| Date | 2026-11-22 |
| Status | Accepted |
| Decision Date | 10/29/2026 |
| Deciders | Zane Brainard, Calvin Grabowski, Dominic Maluski, Clotilde Pierson, Alex Ulbrich |

## Problem and Context

The Daylighting Innovation and Analysis Lab (DIAL) at Oregon State University uses a mobile trailer near Richardson Hall to study how daylight affects people. It is currently run by Professor Clotilde Pierson, who is also the partner for this project. The trailer has an always-on Windows desktop, instruments that measure lighting conditions, and a Halio controller for electrochromic windows installed on the trailer. The DIAL Control Center application runs on the Windows desktop, and allows researchers to observe sensor data and control the glazing. Additionally, it records readings and commands so researchers can compare results from one study to another [1] [2].

The DIAL Control Center application contains two environments: development and production. The development environment can run on a teammate’s machine from anywhere. By default, it generates simulated sensor data in real time [3]. The production environment runs on the trailer PC, which can reach the physical controller and instruments. Some instruments are connected directly to the Windows host and read by the Sensor Agent [2].

The decision is how our team should remotely access the production system to test code changes under real conditions. Teammates need to be able to test their builds on the production environment and see how it handles real-life physical sensor readings and error states [2]. Not coming to a decision will delay our project partner’s winter & sprint stretch goals, including features such as research study scheduling, instrument error alerting, and automatic sync of logged data to a campus storage space [1].

With on-site access only, a teammate has to arrange a trailer visit to find out whether a change that works in development behaves the same way with a real instrument. This has the potential to slow down fixes that would depend on prod environment real-life conditions. For example, a study could appear to work in the simulator while a real sensor stops reporting midway through.

## Options

### Option A: Tailscale

Tailscale is available on Windows, macOS, and Linux [4]. It handles much of the setup for an encrypted mesh network, called a tailnet [5]. A teammate could open the production app in a local browser while it runs on the trailer PC. However, the team would need to manage member accounts and access rules [6] within the tailnet. The implementation of Tailscale is conditioned on our project partner supporting a remote-connection solution with lower customization options for networking administration.

### Option B: Team-Managed WireGuard VPN

WireGuard is a free and open-source VPN tool available on the platforms used by our team [7]. The team would manage peer keys, endpoints, routes, and firewall rules [8]. This would give our partner more control over the VPN and leaves the team responsible for getting an endpoint reachable and removing access when someone leaves. A teammate could access the hosted production app in a browser. WireGuard would make sense if our partner wanted a team-managed VPN and someone could maintain it and eventually hand it off.

### Option C: AnyDesk

AnyDesk is a remote desktop tool that allows developers to connect and control another computer’s OS [9]. Our team would install it on the trailer PC, set up unattended access, and connect from approved computers. A teammate could then deploy and test a build on the Windows desktop during the same session. AnyDesk would require a paid license [10], and additionally a shared testing schedule between our team. The standard paid license starts with one concurrent connection [11]. AnyDesk would make sense if our partner approved remote desktop access and one teammate at a time could handle deployments and tests.

### Option D: Do Nothing

If we chose to do nothing, access to the production environment would remain as on-site only. To test code changes against the hardware, teammates would have to schedule trailer visits ahead of time. There would be no new software cost or remote path into the system. The cost comes from the time spent arranging and making visits. This is not a reasonable choice, as it is one of our project partner’s fall stretch goals to have a procedure for remote connection to the DIAL Control Center [1]

## Analysis

### Security

As of now, the Halio controller accepts requests without authentication from within its isolated trailer network [12]. Because of this, access to the hosted production app should be considered carefully for security. Additionally, both the browser interface and the API it uses can control the glazing within the DIAL Control Center [2].

The WireGuard protocol uses modern cryptography, including Curve25519 and ChaCha20 [7]. Additionally, an IEEE conference paper comparing WireGuard with OpenVPN and L2TP/IPsec reported improvements in speed and reliability and attributed them to its cryptography and more efficient codebase [13]. Tailscale uses WireGuard to encrypt both direct and relayed connections [14].

Additionally, Tailscale reported in 2022 that it had completed a SOC 2 Type II audit, which assessed whether the company’s controls were implemented and effective over the period reviewed [15].

However, the security of a team-managed Wireguard VPN depends on the team’s experience and comfort with networking & security. Tailscale handles VPN setup processes like connection negotiation and relay fallback, which in turn reduces the amount of VPN setup the team has to manage. The team still has to configure who can reach the production app [14] [6].

AnyDesk supports session logs, access controls, and two-factor authentication [16]. Additionally, it documents TLS 1.3 and 256-bit AES transport encryption [16]. Notably however, AnyDesk disclosed a compromise of its production systems and reset web portal passwords as a precaution on February 2nd, 2024 [17].

### Setup and Maintenance

WireGuard would require an active maintainer to perform duties such as configuring a reachable endpoint and distributing peer configurations [8]. Tailscale handles more of the connection setup, but someone would still need to own the tailnet and maintain its membership and access rules [5] [6]. Additionally, AnyDesk would need to be installed on the DIAL Control Center desktop so the service starts again after a restart [18]. The partner should designate someone to manage the subscription, update the client, and review access for each of these 3 options.

### Cost

Tailscale’s free Personal plan supports up to six users. The equivalent six seats on its paid Standard plan would cost $48 per month at the listed rate of $8 per user, exlcuding any educational discounts. Our partner would need to confirm eligibility and the actual number of seats that would be warranted [19] [20]. WireGuard has no subscription fee for the software, but a reachable endpoint would require someone to spend time configuring and maintaining it [7]. AnyDesk classifies university use as commercial [10]. Its pricing page lists Standard at a cost of $39.92 per month, billed annually for one concurrent connection [11]. Sticking to on-site access has no new subscription fee, with travel and scheduling falling on the team.

### Interacting With Prod

Options A and B (Tailscale & WireGuard) could let teammates open the production app in a browser on their own computers. Running a production build on a teammate’s computer would require access to the production configuration and services that build depends on. Some instruments are read through the Windows Sensor Agent on the trailer PC, so VPN connectivity alone would leave part of that setup potentially unfeasible to reproduce [2] [3].

With Option C (AnyDesk), teammates would use AnyDesk to connect directly to the DIAL Control Center desktop. To test a change, they would pull the revision they want to verify, then rebuild, redeploy the app container, and finally open the updated app in a browser on the trailer PC. The FastAPI service would continue to use the trailer’s existing production configuration, data storage, and hardware connections [2] [3]. Rebuilds would also need to be coordinated and planned around for when the lab is not collecting research data.

We still need to measure session responsiveness on the trailer’s 4G connection. Tailscale can fall back to a relay, which can add latency and reduce throughput [14]. AnyDesk has to transmit the desktop display, and internet interruptions can end the session [21]. The question for our team is whether someone can stay connected consistently long enough to deploy a revision and check that sensor readings keep updating. The app and instruments should continue to work locally if remote access drops [1].

## Recommendation and Verification Plan

Overall, I recommend implementing AnyDesk as the remote connection option for the DIAL Control Center. The team’s most immediate goal is to test changes against the production system already running on the trailer PC. Furthermore, I argue that the paid license is justified if teammates can efficiently and consistently complete routine production checks remotely. However, the main trade-off of imeplementing AnyDesk is that everyone shares one machine, so rebuilds and tests will need to be coordinated by our team.

Assuming the partner approves the installation and access list, and AnyDesk is deployed on the trailer, the folowing checks should be run from outside the trailer network to confirm it is working as intended:

1. **Connect from off-site:** Each authorized teammate uses their usual computer to connect and reach the Windows desktop without anyone on-site accepting the session [9]. Record time to connect and any dropped sessions. This passes when every authorized teammate can connect and use the desktop.
2. **Check authentication and revocation.** Start a new session. It passes if an incorrect password or second factor is rejected and an approved client can connect with both factors [9]. Remove an approved test client from the access list and confirm a new connection from it is denied even with the correct credentials [22].
3. **Reconnect after a restart.** Restart the trailer PC during an appropriate time window. This passes if a teammate reaches the Windows sign-in screen through AnyDesk within five minutes of initiating the restart, without someone on-site signing in or opening AnyDesk [18].
4. **Check data restrictions, if necessary** Using harmless test text and a dummy file, confirm that any file transfer and clipboard functions are blocked, if desired by the project partner [23].

## Constraints

### Licensing

AnyDesk’s policy states that it will require a paid license for university use [10]. Before enabling access, the partner should confirm a subscription owner, and monthly budget. Furthermore, one concurrent connection means the team must coordinate testing/deployment windows at separate times from other teammates.

### Partner Approval and Data Use

The project partner owns the trailer PC and must approve the installation. Before enabling unattended access, the partner should also name who can connect and who can grant or revoke access. The approved users and Windows permissions should be limited to what each person needs.

The production database and site configuration should stay on the trailer PC, with backups handled through the existing process [1] [3]. The partner should confirm whether files, clipboard data, or recordings can leave the trailer. For the initial rollout, leave file copying, clipboard sharing, session recording, and TCP tunneling disabled unless the partner approves a need for them [22] [23].

### Other Constraints

Our project does not operate under any IP restrictions, and additionally, our DIAL Control Center codebase operates as a public repository under the GPL-3.0 license. Our project is also not under an NDA.

For more sensitive information, our team has a private, invite-only repo containing vendor documentation, and configuration parameters.

## Delegation and Validation

### Delegation

I used AI to research Tailscale, WireGuard, and AnyDesk, with a focus on how each option connects teammates to production and what the team would need to configure. Additionally, after adding AnyDesk, I used AI to reorder the citations and update the in-text references.

I also used a local AI agent for a supplemental review to revise my rough draft, and suggest changes to sharpen my arguments in the analysis, options, and problem/context sections.

### Validation

I independently reviewed the cited sources and checked that the numbered references supported the claims they accompanied. As an example, one decision that depended on this review was how to compare the costs of each option. AnyDesk’s university-use FAQ classifies university use as commercial [10], so I treated a paid license as a requirement.

My remaining checks are to confirm with the partner what permissions the remote desktop users actually need, as well as specifics on file transfer/clipboard copying.

## Decision

On October 29, 2026, the DIAL Control Center team decided to implement AnyDesk as the remote connection option. As of now (11/22/2026), the AnyDesk deployment has not been officially verified through the verification plan, and will additionally require discussions with our project partners on role-based access, and file sharing/clipboard policies.

## References

[1] DIAL Control Center requirements.md. <https://github.com/radiantlab/GlazingControlApp/blob/main/docs/requirements.md>

[2] DIAL Control Center design.md. <https://github.com/radiantlab/GlazingControlApp/blob/main/docs/design.md>

[3] DIAL Control Center DEV-SETUP.md. <https://github.com/radiantlab/GlazingControlApp/blob/main/DEV-SETUP.md>

[4] Install Tailscale on any device. Tailscale Docs. <https://tailscale.com/docs/install>

[5] What is a tailnet? Tailscale Docs. <https://tailscale.com/docs/concepts/tailnet>

[6] Grants syntax. Tailscale Docs. <https://tailscale.com/docs/reference/syntax/grants>

[7] WireGuard: Fast, Modern, Secure VPN Tunnel. WireGuard. <https://www.wireguard.com/>

[8] Quick Start. WireGuard. <https://www.wireguard.com/quickstart/>

[9] Set up Unattended Access. AnyDesk Help Center. <https://support.anydesk.com/docs/unattended-access>

[10] Free Online Collaboration with Remote Desktop for Students. AnyDesk. <https://anydesk.com/en/students>

[11] Pricing for Remote Desktop. AnyDesk. <https://anydesk.com/en/pricing>

[12] ADR 0005, Halio v3 is unauthenticated and LAN-only. DIAL Control Center. <https://github.com/radiantlab/GlazingControlApp/blob/main/docs/adr/0005-halio-v3-is-unauthenticated-and-lan-only.md>

[13] A. V. Ostroukh, C. B. Pronin, A. A. Podberezkin, J. V. Podberezkina, and A. M. Volkov. “Enhancing Corporate Network Security and Performance: A Comprehensive Evaluation of WireGuard as a Next-Generation VPN Solution.” SYNCHROINFO, 2024, pp. 1–5. <https://ieeexplore.ieee.org/abstract/document/10617501>

[14] Connection types. Tailscale Docs. <https://tailscale.com/docs/reference/connection-types>

[15] Anderson, D., Lubman, R., Gentry, D., and Crawshaw, D. What we learned (and can share) from passing our SOC 2 Type II audit. Tailscale, September 6, 2022. <https://tailscale.com/blog/soc2-type2>

[16] Safe Remote Desktop Solutions for Remote Access Security. AnyDesk. <https://anydesk.com/en/security>

[17] AnyDesk Incident Response 2-2-2024. AnyDesk. <https://anydesk.com/en/public-statement-2-2-2024>

[18] Installation, Portable vs. Installed. AnyDesk Help Center. <https://support.anydesk.com/docs/portable-vs-installed>

[19] Pricing. Tailscale. <https://tailscale.com/pricing>

[20] Free pricing plans and discounts. Tailscale Docs. <https://tailscale.com/docs/account/manage-plans/free-plans-discounts>

[21] Session ended unexpectedly. AnyDesk Help Center. <https://support.anydesk.com/docs/session-has-ended-unexpectedly>

[22] AnyDesk client settings, including access control and recording. AnyDesk Help Center. <https://support.anydesk.com/docs/settings>

[23] Session settings, including file transfer, clipboard permissions, and TCP tunneling. AnyDesk Help Center. <https://support.anydesk.com/docs/session-settings>

[24] AnyDesk licenses. AnyDesk Help Center. <https://support.anydesk.com/docs/anydesk-licenses>

## Revision Log

I only had 1 reviewer for my RFC draft; the second reviewer is a local AI agent that I gave the RFC instructions to

| Source | Feedback | Decision | Where or Why |
| :--- | :--- | :--- | :--- |
| Tetsuya Bassler (Reviewer 1) | Project introduction needs additional context; what are the needs/objectives of the DIAL control center, what is the hardware architecture, and what is the end-goal of the project | Changed | Added a new paragraph in the Problem and Context section introducing the DIAL Control Center, and its architecture. This is specifically found in the first paragraph of the Problem & Context section. |
| Tetsuya Bassler (Reviewer 1) | The verification plan needs to be more precisely worded, to make it clear when failure is detected. Additionally, it should address edge cases, such as the trailer computer restarting. | Changed | Modified the verification plan to be much more precise, as well as addressing the computer restart edge case. Additionally, I added the direct pass/fail criterion for each verification step. Changes were specifically made on the verification steps |
| Tetsuya Bassler (Reviewer 1) | The DIAL Control Center trailer could potentially use the existing OSU VPN remote connection. | Rejected | The DIAL Control Center is off-the-grid from the OSU network, and relies on a 4G AT&T router for internet, rather than the OSU WiFi network. Therefore, this is not a viable option for remote connection. |
| AI Agent (Reviewer 2) | The options section should be clearer on what remote access looks like for a teammate, including how the production app would run. | Changed | Added a new “Interacting With Prod” subsection to the analysis section. Changes were limited to just this new subsection. |
