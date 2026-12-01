# SOP-023: Active Directory User Name & Email Attribute Update (`INC8254598`)

## Issue Symptom
User (**Keisha**, Benefits) submitted request **INC8254598** reporting that newly hired **Recruiting Coordinator** **Nia Okafor** was provisioned under her maiden name prior to marriage and requested updating her Active Directory profile, display name, and corporate email address to **Nia Adeyemi**.

## Diagnostic Steps
1. Reviewed incident **INC8254598** under category **Identity > Account provisioning** (`Service: Active Directory`, `Service Desk Tier 1`).
2. Verified requester authorization (**Keisha**, Benefits/HR) for the employee name-change request.
3. Opened **Active Directory** and located the existing user object under `Corp / Employees / Human Resources`, confirming legacy maiden-name attributes across **Display name**, **E-mail**, and **Account** login properties.

## Root Cause
Onboarding account was provisioned prior to the employee's legal name change, requiring updates to Active Directory directory attributes and email identity records.

## Resolution Steps
1. Opened **Active Directory** and navigated to `Corp / Employees / Human Resources`.
2. Opened **Properties** for the user account and updated attributes under the **General** tab:
   * **Display name:** Changed from `Nia Okafor` to `Nia Adeyemi`
   * **E-mail:** Updated to new corporate email format (`[REDACTED - Corporate Email Policy]`)
3. Checked the **Account** tab to ensure the user logon name/username matched the updated surname (`nadeyemi`) and clicked **Apply** and **OK** (`Account properties updated`).
4. Messaged the requester (**Keisha**) via chat to confirm that Nia Adeyemi's directory name and email address were updated.

## Verification
Confirmed in Active Directory Properties that **Nia Adeyemi** displays updated name and email attributes under `Corp / Employees / Human Resources`, notified Keisha, documented resolution notes, and closed ticket `INC8254598`.
