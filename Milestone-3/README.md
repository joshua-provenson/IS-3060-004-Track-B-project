# Milestone 3: AI-Enabled Customer Engagement Prototype

**Lab:** Lab 8 – AI Social Media Assistant (Custom GPT / ChatGPT Project)
**Team:** The Avalanches – Brady Blum, Cannon Collinson, Joshua Provenson
**Course:** IS 3060, Section 004

## Project Context

Wasatch Outfitters Collective (WOC) has grown to the point where customer support is hard to manage. Customers contact WOC by phone, email, web form, and Instagram DM, but these channels run independently with no centralized CRM. Customers get inconsistent answers, staff repeat the same routine answers, and managers cannot see customer trends. Leadership wants AI to assist support staff, not replace them.

Milestone 1 showed that Email and Instagram DM carry about 60% of tickets and take roughly 24 hours to resolve, versus about 2 hours for Phone and Web Form. Three topics (Rental Availability, Class Registration, Gear Recommendation) make up about 77% of demand. This milestone prototypes the kind of AI assistant that could handle that routine demand, using a ChatGPT Project built with structured inputs, a knowledge base, and human oversight.

## Artifacts

| Artifact | Description |
|---|---|
| [Lab 8 document (PDF)](./Lab8_AI_Social_Media_Assistant.pdf) | Full lab write-up: system design, project build, four test scenarios, a documented failure and fix, and reflection. |
| Project instructions | An 11-section instruction set covering brand voice, required user inputs, structured Markdown output, a responsible communication policy, and human oversight rules. |
| Knowledge base | Three public organizational sources (mission, code of conduct, annual report) that ground the assistant in organization-specific information. |
| Test results | Four scenarios across Instagram, TikTok, Facebook, and LinkedIn, each evaluated for brand consistency, audience fit, and accuracy. |
| Screenshot evidence | Screenshots of the ChatGPT Project setup, instructions, knowledge base, and tests. |

## What We Built

An AI assistant in a ChatGPT Project that asks the user for six structured inputs (platform, audience, objective, tone, call to action, creativity level) and returns a draft in a consistent table format with a human-review checklist. The lab used Nike as the practice organization.

## Responsible AI Practices Demonstrated

- **Human oversight:** All output is labeled a draft and requires human review before use. Nothing is treated as automatically approved.
- **Guardrails:** The instructions forbid inventing product details, prices, endorsements, or unverified claims, and forbid sharing confidential or personal information.
- **Grounding:** Answers draw on a curated knowledge base instead of general AI knowledge alone.
- **Iterative improvement:** Testing exposed a hallucination risk with product details, so we added a rule requiring verified sources, then retested.

## Connection to WOC

The same design applies to WOC support. Instead of marketing posts, the assistant would answer routine questions on rental availability, class registration, and gear recommendations, using WOC's own policies and product information as its knowledge base. The same controls would carry over: structured inputs, a verified knowledge base, a ban on inventing availability or prices, and human escalation for complex or unclear questions. This directly targets the Email and Instagram DM queues where Milestone 1 found the longest waits.
