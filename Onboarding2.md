# SOP-009: New Hire Active Directory Account Provisioning — Sales OU (`INC8503185`)

## Issue Symptom
Hiring manager (**Marcus**, Sales) submitted onboarding ticket **INC8503185** requesting an Active Directory account for incoming **Account Executive** **Taylor Nguyen**, specifying placement directly inside the **Sales Organizational Unit (OU)**.

## Diagnostic Steps
1. Reviewed approved onboarding request details (`Name: Taylor Nguyen`, `Role: Account Executive`, `Department/OU: Sales`).
2. Verified in **Active Directory Users and Computers (ADUC)** that no duplicate user object existed.
3. Located the target Organizational Unit path: `Corp / Employees / Sales`.

## Root Cause
New Sales department employee required an Active Directory user object provisioned inside the **Sales OU** so Sales-specific Group Policies, CRM/application permissions, and network resources apply upon initial workstation login.

## Resolution Steps
1. Navigated to **`Corp / Employees / Sales`** in **Active Directory**.
2. Created the new user object for **Taylor Nguyen** following standard corporate username naming conventions.
3. Populated user attributes under **Properties > General**:
   * **Display name:** `Taylor Nguyen`
   * **E-mail:** `[REDACTED - Corporate Email Policy]`
   * **Title:** `Account Executive`
   * **Department:** `Sales`
   * **OU:** `Corp / Employees / Sales`
4. Assigned standard Sales security groups under **Member Of** and configured initial logon credentials.
5. Applied settings, documented resolution notes in **INC8503185**, and updated ticket status to **Completed**.

## Verification
Verified in Active Directory Properties that **Taylor Nguyen** is active inside `Corp / Employees / Sales` with proper department attributes and closed ticket `INC8503185`.
