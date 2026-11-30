# Milestone 1: Business Intelligence & Customer Insights

**Lab:** Lab 2 – Tableau Data Visualization
**Client:** Wasatch Outfitters Collective (WOC)

## Overview

WOC customers contact support by phone, email, web form, and Instagram DM, but these channels run independently with no centralized CRM. This milestone analyzes 800 support tickets (January–June 2026) to find where service is slow, what customers ask about most, and what that means for an AI-assisted support strategy.

## Artifacts

| File | Description |
|---|---|
| `Part2_WOC_Dashboard.twbx` | Tableau workbook: "WOC Customer Support — Volume, Speed, and Consistency" |
| Dashboard link | [Tableau Public link here] |
| Consulting memo | Summary below |

**Worksheets in the dashboard:**
1. Count of Tickets by Channel
2. Ticket Volume by Topic
3. Time to Resolution by Channel

**Dataset:** `woc_track_b_support.csv` (800 tickets; channel, topic, resolution time, fee waived, satisfaction score)

## Key Insight

WOC's two busiest channels are also its slowest. Email and Instagram DM carry about 60% of tickets and average roughly 24 hours to resolve, while Phone and Web Form resolve in about 2 hours. Demand is concentrated: Rental Availability, Class Registration, and Gear Recommendation make up about 77% of all tickets.

## How This Addresses the Consulting Question

The same questions that take 24 hours by email are resolved in about 2 hours by phone, which suggests the delay comes from how tickets are routed, not from the questions themselves. Tickets that land in email and Instagram queues wait far longer for the same kind of answer.

## How We Will Use It

- **Scope:** Limit the AI assistant to the top three topics, which covers about 77% of demand and keeps the governance policy narrow.
- **Success metric:** Measure deflection of those topics, not just handle time.
- **Presentation:** Open with the channel volume and resolution-time charts side by side.

