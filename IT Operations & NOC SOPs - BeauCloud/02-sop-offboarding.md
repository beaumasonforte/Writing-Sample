# Document Title: SOP-02 - User De-provisioning & Offboarding

**Document ID:** BEAUCLOUD-OFFBOARD-01  
**System:** BeauCloud Weather Portal  
**Target SLA:** Immediate Security Action (< 15 Min Initiation)  
**Reference:** See [Master Client Matrix](./00-master-access-slas.md#master-client-matrix).  

## Request for User Offboarding, Verify Client & Contract
1. **Receive Notice:** Review incoming service desk ticket for contract termination or individual user offboarding request.
2. **Verify Authority:** Confirm the request originates from an authorized HR manager or designated client contact.
3. **Identify Client & Target:** Identify the client organization (Midwest Logistics or Texas Flight Ops) and targeted user email(s).

## User Role De-provisioning
1. **Log In:** Access the BeauCloud Weather Portal admin dashboard
2. **Locate Profile:** Navigate to User Management and search for the target user's primary email.
3. **Block Sign-In / Disable Account:** Set account status to Disabled / Block Sign-In (do NOT select Delete, to preserve historical audit logs).
4. **Revoke Active Sessions & Advanced Feeds:** Select Revoke All Active Sessions to instantly log the user out of all web browsers, desktop apps, and mobile portal sessions. For Enterprise Tier accounts, ensure active access to AI-assisted forecasting and advanced data feeds is also terminated.

## Feature & API Key Revocation
1. **Toggle Off Data Modules:** Toggle OFF all active data feeds (Surface station data, Live Radar, and AI Forecasting).
2. **Revoke API Keys:** Locate any active API authentication keys tied to the user profile and set status to Revoked / Inactive.
3. **Verify Changes:** Save changes, refresh the user profile page, and verify all permission toggles reflect Disabled/Revoked status.
4. **Repeat for Additional Users:** Execute Steps 2 & 3 for any additional offboarded users in the same request ticket.

## Audit Logs & Ticket Closure
1. **Update Internal Records:** Record user status as OFFBOARDED with the completion timestamp in the client asset management file.
2. **Client Notification:** Send confirmation email using Template: Client Offboarding Notice (populating user name, email, offboarding timestamp, and revoked access tier).
3. **Close Ticket:** Update ticket status to Resolved/Closed.
