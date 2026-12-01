# SOP-017: Active Directory Expired Password Reset & User Identity Verification (`INC8000857`)

## Issue Symptom
User (**Nisha Raman**) returned from two weeks of leave and reported that Windows prompted her with an expired password screen, but self-service password change failed to complete—preventing desktop login and requiring her to submit ticket **INC8000857** from a colleague's workstation.

## Diagnostic Steps
1. Reviewed incident **INC8000857** under category **Identity > Password Reset** (`Service: Identity and Access`), noting that the request originated from a colleague's machine.
2. **Mandatory Identity Verification:** Contacted the requester via chat and verified her identity across multiple directory attributes (Full Name, Department: *Operations*, Role: *Inventory Controller*, Office Location: *Distribution Center*, and Corporate Email) before making any account modifications.
3. Opened **Active Directory** (`ad_nraman`) and inspected the **Account** tab, confirming the account was active (not disabled or locked out) but required an administrative temporary password reset due to password expiration while on leave.

## Root Cause
User's domain password expired during an extended two-week absence, preventing self-service password renewal at the Windows login screen.

## Resolution Steps
1. Verified user identity via chat confirmation against Active Directory attributes.
2. Opened **Active Directory** (`ad_nraman`) and clicked **Reset Password...** under the **Account** tab.
3. Generated a compliant temporary password and enabled **"User must change password at next logon"** so the user sets a private password immediately upon signing in.
4. Communicated the temporary credentials securely to **Nisha Raman** and instructed her to log in on her workstation and set a new password.

## Verification
Confirmed with Nisha Raman that she successfully signed in with the temporary password and updated her domain password, documented resolution notes, and closed ticket `INC8000857`.
