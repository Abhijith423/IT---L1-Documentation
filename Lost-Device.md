# SOP-014: Security Incident Escalation — Lost Corporate Device & MFA Token (`INC9001860`)

## Issue Symptom
User (**Marcus**, Sales) reported losing his company-issued mobile phone on a train. The device contains corporate email access and the **Northline Authenticator (MFA)** app, preventing him from approving sign-in prompts on his laptop and posing an unauthorized access risk.

## Diagnostic Steps
1. Reviewed incident **INC9001860** under category **Security > Lost device** (`Service: Identity`).
2. Verified that the lost device held active corporate credentials and multi-factor authentication (MFA) tokens, requiring immediate remote device wipe, session revocation, and MFA token reset—privileges restricted to L2/Security Operations.
3. Contacted the user (**Marcus**) via chat to advise him not to attempt self-service workarounds while Security revokes the lost token and provisions replacement access.

## Root Cause
Physical loss of a corporate mobile endpoint with active email and MFA authenticator tokens requires privileged Identity/Security administrative actions (session revocation, MDM remote wipe, and MFA re-enrollment) beyond Tier 1 Service Desk permissions.

## Resolution Steps
1. Messaged the user (**Marcus**) to confirm receipt of the urgent security report and inform him that the incident was being escalated immediately to the Security/Identity team.
2. Documented the escalation details and gathered user context in **Resolution notes**.
3. Updated the ticket **Workflow Status** to **Escalated** and selected **Security incident — routed to Security team** as the escalation/resolution reason.
4. Routed the ticket to the designated Security escalation team so active tokens could be revoked and MFA re-enrolled safely.

## Verification
Confirmed ticket `INC9001860` was properly documented, categorized as a security escalation, and transferred to the Security/Identity team with the user notified.
