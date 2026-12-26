# Document Title: SOP-01: User Provisioning & Onboarding

**System:** BeauCloud Weather Portal  
**Target SLAs:** Standard (1-2 Business Days) / Enterprise (4 Hours)  
**Reference:** See [Master Client Matrix](./00-master-access-slas.md#master-client-matrix).  

## Request Intake & SLA Assignment
1. **Receive Request:** Review the incoming service desk ticket for a new user creation request.
2. **Identify Client:** Confirm the client organization name (Midwest Logistics or Texas Flight Ops)
3. **Assign SLA Priority:**
   * **Standard Tier:** Set ticket priority to Standard (1-2 business days turnaround)
   * **Enterprise Tier:** Set ticket priority to Priority (4-hour turnaround)

## Contract & User Role Verification
1. **Cross-Reference Contract Matrix:** Check the [Master Client Matrix](./00-master-access-slas.md#master-client-matrix) to determine the user’s allocated permissions
2. **Determine Access Scope:**
   * **If Standard Tier:** Provision as Standard User with access restricted to surface station data, daily summary reports, and basic API access (max 1,000 calls)
   * **If Enterprise Tier:** Provision as Power User with full access to surface station data, live radar, and high-frequency/unlimited API access

## Admin Portal Setup
1. **Log In:** Access the BeauCloud Weather Portal admin dashboard
2. **Create Profile:** Navigate to User Management → Add New User and input the user’s first and last name and primary business email (`first.last@clientdomain.com`).
3. **Configure Features:** Toggle ON the corresponding data feeds and modules for sensor summaries, live radar, and API access based on the client’s subscription tier.
4. **Generate Credentials:** Create a temporary initial password for the user.
5. **Repeat for Additional Users:** Repeat the above items in Step 3 of SOP-01 for any additional users in the same company.

## Secure Delivery & Ticket Closure
1. **Securely Deliver Credentials:** Through a secure channel, send the password link to the new user(s)
2. **Update Internal Records:** Ensure the new user is recorded on the BeauCloud Weather Portal and the client’s internal information table that holds their assets and current active users.
3. **Notify Client & Close Ticket:** Notify each new user within the company of their setup finalization, provide onboarding instructions, and update ticket status to Resolved/Closed.
