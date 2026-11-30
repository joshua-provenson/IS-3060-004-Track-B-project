# Milestone 4: Cloud Infrastructure Evaluation

**Lab:** Lab 5 – Google Cloud Compute Engine
**Team:** The Avalanches – Brady Blum, Cannon Collinson, Joshua Provenson
**Course:** IS 3060, Section 004

## Project Context

Wasatch Outfitters Collective (WOC) needs a centralized platform for customer support: a CRM, an AI assistant for routine questions, and dashboards. Support currently runs through disconnected channels (phone, email, web form, Instagram DM). This milestone evaluates how that kind of service could be hosted in the cloud.

## Artifacts

| Artifact | Description |
|---|---|
| [Lab 5 write-up (PDF)](./Lab5_Google_Cloud_VM.pdf) | Written answers on why businesses choose cloud over physical servers, the business advantages of virtual machines, what drives cloud costs, and a business reflection on scale and tradeoffs. |
| Screenshot: VM instances | Google Cloud Compute Engine console showing two running VMs (`gcelab` and `gcelab2`) in zone us-east4-c. |
| Screenshot: nginx test | Browser view of the default nginx welcome page served from the VM's external IP, confirming the web server was deployed and reachable. |

## What We Did

We created virtual machines in Google Cloud Compute Engine, installed the nginx web server, and confirmed it was publicly accessible. We then evaluated the deployment from a business perspective.

## Key Takeaways

- **Cost model:** Cloud replaces large up-front server purchases with pay-as-you-go costs. The biggest cost drivers are compute (CPU, RAM, uptime, GPUs), storage, network traffic, and managed services.
- **Scalability and cost tradeoff:** A small, low-cost VM suits low demand, but handling about 10x more customers would call for autoscaling groups and larger instances. Lower cost limits performance and requires manual scaling; higher scalability costs more but reduces operational risk and improves customer experience.
- **VM benefits:** VMs are isolated from each other, use hardware efficiently, and are easy to clone and move across regions.

## Connection to WOC

WOC's support volume is modest (800 tickets over six months, roughly 4 to 5 per day), so a small deployment, or a managed CRM service, would likely be enough at first. Cloud hosting would let WOC start small and grow if AI-assisted support brings in more customer contacts, without buying hardware. Reliability and security needs, such as protecting customer data and keeping the support system available, would be key criteria when choosing between hosting our own VM and using a managed CRM.
