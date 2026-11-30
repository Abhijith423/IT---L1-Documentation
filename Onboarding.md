# SOP-003: New Hire Active Directory Provisioning & OU Placement (`INC9261741`)

## Issue Symptom
HR (Priya) submitted onboarding request **INC9261741** to provision a new Active Directory user account for **Morgan Ellis** (Title: *HR Coordinator*, Department: *Human Resources*), emphasizing that the account must be placed directly in the **Human Resources Organizational Unit (OU)** rather than the default container to prevent Group Policy (GPO) conflicts.

## Diagnostic Steps
1. Reviewed approved onboarding request details (`Name: Morgan Ellis`, `Role: HR Coordinator`, `Department/OU: Human Resources`).
2. Verified in **Active Directory** that no duplicate user object existed for `mellis@northline.corp`.
3. Located the target Organizational Unit path: `Corp / Employees / Human Resources`.

## Root Cause
New employee Active Directory account required provisioning directly inside the department-specific **Human Resources OU** so HR-specific Group Policies and access permissions apply automatically upon first login.

## Resolution Steps
1. Navigated to the **`Corp / Employees / Human Resources`** Organizational Unit in **Active Directory**.
2. Created the new user object for **Morgan Ellis** (`mellis@northline.corp`).
3. Configured user profile attributes under **Properties > General**:
   * **Display name:** `Morgan Ellis`
   * **E-mail:** `mellis@northline.corp`
   * **Title:** `HR coordinator`
   * **Department:** `Human Resources`
   * **OU:** `Corp / Employees / Human Resources`
4. Assigned required HR security groups under the **Member Of** tab and configured initial logon credentials.
5. Clicked **Apply** and **OK** to save the user configuration, then updated the ticket resolution notes.

## Verification
Verified in Active Directory Properties that Morgan Ellis resides under `Corp / Employees / Human Resources` with the correct department attributes and security group memberships before closing ticket `INC9261741`.
