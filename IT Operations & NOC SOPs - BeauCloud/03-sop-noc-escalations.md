# Document Title: SOP-03 - NOC Off-Hours Alert Escalations

**Document ID:** BEAUCLOUD-NOC-01  
**System:** BeauCloud Weather Portal / Sensor Network  
**Target SLAs:** Global Outage (P1: < 15 Min) | Enterprise Tier (P2: < 30 Min) | Standard Tier (P3: Next Business Day)  
**Reference:** See [Master Client Matrix](./00-master-access-slas.md#master-client-matrix) for client contract tiers and the [Internal NOC Escalation Contacts Matrix](./00-master-access-slas.md#internal-noc-escalation-contacts-matrix) for engineer phone numbers.  

## Alert Notices & Verification
1. **Automated Noise/False Alert Filtering:** System monitoring tools (Datadog) ingest raw telemetry alerts. Automated AI filtering suppresses false positives (e.g., brief rain fade or API call delays).
2. **Ticket Generation:** Alerts that exceed failure thresholds are automatically logged into the NOC queue with detailed diagnostic logs.
3. **Manual NOC Verification:** The on-call NOC Engineer manually reviews the alert in the monitoring dashboard and runs a manual ping test to confirm an active outage before initiating escalation.

## Incident Severity Classification
Categorize the verified incident into one of three operational escalation paths:

* **Path A - Global System Outage (P1 Critical):** Core data ingestion pipeline, database, or portal authentication/login down. Impacts 50% - 100% of client accounts.
* **Path B - Enterprise Single-Client Issue (P2 High):** Local data feed failure, partial or full radar outage, or API error that affects an Enterprise Tier client
* **Path C - Standard Single-Client Issue (P3: Medium):** Localized API limit warning, reporting delay, or partial user login issue that affects a Standard Tier client.

## Escalation Paths & Call Tree Execution

### Path A SOP (Global System Outage - Affects All Clients)
* **15-Minute SLA:** NOC Engineer must acknowledge ticket within 15 minutes.
* **Internal Call Tree:** Initiate phone call escalation to listed Internal NOC Escalation Contacts based on outage issue (see [Internal NOC Escalation Contacts Matrix](./00-master-access-slas.md#internal-noc-escalation-contacts-matrix))
* **Outage Notice:** Send a Major outage/incident notice to all BeauCloud user contacts via Atlassian Statuspage and set Incident to “Investigating.”

### Path B SOP (Enterprise Priority Client Issue)
* **30-Minute SLA:** NOC Engineer acknowledges ticket and initiates localized troubleshooting.
* **Outage Notice:** Send an outage/incident notice to specific client BeauCloud user contacts via Atlassian Statuspage and set Incident to “Investigating.”
* **Execute Client Call Tree:** If the issue is unresolvable within 30 minutes, call the listed contacts from the [Master Client Matrix](./00-master-access-slas.md#master-client-matrix).
* **Internal Call Tree:** Initiate phone call escalation to the listed On-Call Enterprise Tier Systems Lead.
* **Status Updates:** Provide status updates via Statuspage to the specific client contacts every 30 minutes until resolution.

### Path C SOP (Standard Client Issue)
* **Queue Assignment:** The detailed ticket is automatically routed to the ticket queue with the notice of “Next-Business-Day Resolution”.
* **Automatic Client Notice:** Client receives an auto-reply of the created ticket: “Request has been logged under Standard SLA; support team will review at 8:00 AM MT during business hours.”
* **No After-Hours Contacting:** No overnight phone calls to clients are executed.

## Incident Documentation & Closure
1. **Timeline Logging:** Record all troubleshooting actions with specific times, ping verification tests, additional troubleshooting/notes, and phone calls in the ticket.
2. **Resolution Notice:** For Path A and Path B, send a final Incident Resolution Summary through Atlassian Statuspage to affected clients once feeds stabilize and the incident is resolved.
3. **Ticket Closure:** Update ticket status to Resolved/Closed and tag for morning NOC and engineering teams to review.
