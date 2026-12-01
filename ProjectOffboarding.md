# SOP-022: Active Directory Security Group Removal — Project Access Offboarding (`INC8258501`)

## Issue Symptom
User (**Ravi**, Finance) submitted access administration request **INC8258501** following the completion of **Project Orion**, requesting that **Lucia Ferraro** be removed from the **Orion** security group while retaining all existing Finance department permissions.

## Diagnostic Steps
1. Reviewed incident **INC8258501** under category **Identity > Account administration** (`Service: Active Directory`, `Service Desk Tier 1`).
2. Verified requester authorization and confirmed that only project-specific group membership should be revoked without disrupting standard department access.
3. Opened **Active Directory** (`ad_lab_lferraro`) and inspected the **Member Of** tab under **Lucia Ferraro Properties**, identifying active membership in the **Project Orion** group alongside core Finance groups (`Domain Users`, `Finance-Staff`, `DL-Finance`).

## Root Cause
Concluded project lifecycle (**Project Orion**) required revocation of temporary project workspace security group membership to maintain Role-Based Access Control (RBAC) and least-privilege compliance.

## Resolution Steps
1. Opened **Active Directory** and located **Lucia Ferraro** under the **Finance** Organizational Unit.
2. Opened **Lucia Ferraro Properties > Member Of**.
3. Selected the **Project Orion** security group and clicked **Remove** to revoke project workspace access.
4. Verified that baseline memberships (`Domain Users`, `Finance-Staff`, and `DL-Finance`) remained intact, then clicked **OK** to save changes.
5. Messaged the requester (**Ravi**) via chat to confirm removal of the Project Orion group access.

## Verification
Confirmed in Active Directory Properties that **Lucia Ferraro** is removed from the **Project Orion** security group while retaining Finance permissions, verified with Ravi, documented resolution notes, and closed ticket `INC8258501`.
