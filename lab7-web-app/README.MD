# Lab 7: Building a Web Page with ChatGPT (Business Process Improvement)

**Course:** IS 3060, Section 004
**Author:** Joshua Provenson
**Used in:** Final presentation (AI-assisted build method)

## Overview

In this lab I used ChatGPT to build and improve a responsive web page that supports a business process, then reflected on how each draft improved the process. The practice case is a **marketing campaign request and approval process**, not WOC. It is included because it documents how we build prototypes with AI prompts, which is the method behind our WOC prototypes.

## Business Process

- **Business area:** A marketing department that plans, develops, and manages campaigns.
- **Process:** Campaign request and approval. Employees submit campaign requests, track their status, and monitor approval.
- **Users:** Marketing staff who create requests, and project managers and supervisors who review, approve, or reject them.
- **Problem:** Requests were handled through emails and spreadsheets, which led to lost information, incomplete requests, delays, and poor communication.

## Artifacts

| Artifact | Description |
|---|---|
| [`index_v1.html`](./index_v1.html) | Draft 1: as-is process page. |
| [`index_v2.html`](./index_v2.html) | Draft 2: improved process with request form and status tracker. |
| [`index_v3.html`](./index_v3.html) | Draft 3: innovative process with filterable status dashboard. Download and open in a browser to use it. |
| [`prompt_log.txt`](./prompt_log.txt) | The three ChatGPT prompts and responses used to build the drafts. |
| [`Lab7_Reflection_Provenson.docx`](./Lab7_Reflection_Provenson.docx) | Full lab write-up with reflection and learning-outcome connection. |
| [`screenshots/`](./screenshots) | Screenshots of each draft. |

## Draft Comparison

| Draft | Main Features | Process Changes | Expected Benefit |
|---|---|---|---|
| 1: As-Is | Home, About, Process Updates, and Contact sections | Describes the current email-and-spreadsheet process | Basic information, but does not significantly reduce delays or missing details |
| 2: Improved | Online request form with validation, status tracker, approval workflow | Employees submit online; project managers and supervisors review and update statuses | Fewer incomplete requests, better communication, accountability, and organization |
| 3: Innovative | Request form with required fields and success message, filterable status dashboard | Standardized request information; filter by Pending, Approved, In Progress, Completed | Less follow-up email, more transparency, easier monitoring by managers |

### Screenshots

| Draft 1 | Draft 2 | Draft 3 |
|---|---|---|
| ![Draft 1](screenshots/draft1.png) | ![Draft 2](screenshots/draft2.png) | ![Draft 3](screenshots/draft3.png) |

## What Draft 3 Does

- **Request form:** Requires requester name, work email, department, campaign name, objective, launch date, target audience, budget, channels, and success measure, then shows a success confirmation.
- **Status dashboard:** A table of campaign name, owner, budget, deadline, and status, with a filter by status. New submissions appear as Pending.
- **Approval tracker:** Role-based actions for requester, project manager, and supervisor, plus activity history and search.
- **Technology:** HTML, CSS, JavaScript, and Bootstrap 5, running entirely in the browser.

**Limitations:** Data is stored only in the browser's local storage and is not shared between users. The role selector is a demonstration with no authentication. A real system would need a shared database and sign-in.

## Reflection

ChatGPT acted as an information systems resource by generating website code, organizing content, and helping identify process weaknesses and improvements. The original process relied on emails and spreadsheets, so information could be lost, requests could be incomplete, and approvals could back up. Draft 2 changed both process structure (a defined submission and approval workflow) and process resources (an online form and status tracker instead of emails and spreadsheets). Draft 3 standardized requests with a confirmation message and added a dashboard so progress is easier to follow. I learned that continuous process improvement means identifying problems, making changes, and evaluating the result, with each draft building on the last.

## Connection to WOC

The same pattern applies to WOC support. Our current-state analysis found no shared record and no view of ticket status across channels. A filterable status dashboard and clear ownership, like those in Draft 3, are the kind of view a WOC CRM would give support managers. The prompt-and-improve method used here is also how we approached our WOC prototypes.

## Connection to My Learning Outcome

**Outcome:** Improving business efficiency. This lab showed me how to evaluate a department's workflows with a critical, analytical mind, and how critical thinking and problem solving expose weaknesses and opportunities in business practices. As a business administration major heading toward management, I expect to oversee departments and look for ways to make their processes more efficient.

