# IS-3060-004: Track B (AI & Analytics): Wasatch Outfitters Collective

**Team:** The Avalanches (Joshua Provenson, Brady Blum, Cannon Collinson)
**Course:** IS-3060-004, Information Systems

## Project track
We worked on **Track B: AI & Analytics**. In this track we act as information systems consultants for Wasatch Outfitters Collective (WOC). We use business intelligence, customer data, and responsible AI to improve decision making, customer support, and the customer experience.

## WOC problem statement
WOC customers contact the company by phone, email, web form, and Instagram DM, and these four channels run separately with no central CRM. As a result, customers get inconsistent answers, staff repeat the same routine questions, managers cannot see support trends, and customer data is scattered.

In our analysis of 800 tickets (Jan–Jun 2026), Email and Instagram DM make up 60% of tickets and average about 24 hours to resolve, compared with about 2 hours for Phone and Web Form. Three topics (Rental Availability, Class Registration, Gear Recommendation) account for 77% of tickets.

## Our recommendation
Recommend a phased, human-supervised AI support assistant for WOC's top three topics, running on a single managed CRM, with a dashboard to track results.

## Repository contents

| Folder | Lab | What it contains |
|---|---|---|
| `Milestone-1` | Lab 2, Tableau | Tableau dashboard and consulting memo analyzing ticket volume, resolution time, and topics by channel. This is the evidence base for the project. |
| `Lab-3-Thunkable` | Lab 3, Thunkable | A WOC self-service FAQ mobile app prototype (Rental Info, Class Info, Late Fees, Contact Us, and a "Still need help?" escalation to staff), with screenshots and a reflection. It uses sample content and does not include AI. |
| `Milestone-2` | Lab 6, Gemini | AI-assisted analysis of the current support process and a recommended AI-enabled support strategy. |
| `Lab-7-Campaign-Desk` | Lab 7, ChatGPT web build | A web page built through three AI-prompted iterations (`index_v1`–`v3`), with the full prompt log, screenshots, and reflection. It shows our AI-assisted build method. |
| `Milestone-3` | Lab 8, Custom GPT | Design and testing of a custom AI assistant, including its knowledge base, test scenarios, a failure case, and review and escalation rules. |
| `Milestone-4` | Lab 5, Google Cloud | Evaluation of cloud hosting for a CRM based on cost, scalability, reliability, and security. |
| `Milestone-5` | Lab 10, AI strategy | An executive proposal on pilot-first adoption, build versus buy, and privacy and vendor risk. |

Each folder has its own README that describes the artifacts and what they show.

## How the work fits together
- **Diagnose:** the Tableau dashboard (Lab 2) shows where support is slow and which topics dominate.
- **Design:** the process analysis (Lab 6) and platform evaluation (Lab 5) shape a single managed CRM.
- **Build and test:** the FAQ app (Lab 3) and the AI-assisted web build (Lab 7) show prototyping; the custom assistant (Lab 8) tests AI behavior and its limits.
- **Govern and roll out:** the AI proposal (Lab 10) supports a pilot-first, human-supervised rollout.

## Notes
- Labs 6, 7, 8, and 10 used practice cases from other companies. We treat them as evidence of method, not of WOC data. WOC findings come from the Milestone 1 dataset.
- The Track B guide lists a sixth milestone (Lab 11) that was never assigned, so it is not included.
- Dashboard limits: customer satisfaction is flat (about 3.0), 30% of tickets have no score, and there is no staffing data.
