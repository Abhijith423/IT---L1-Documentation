# SOP-020: Active Directory Computer Account Containment — Stolen Loaner Laptop (`INC8276998`)

## Issue Symptom
User (**Henry Liu**) reported that a corporate loaner laptop (`NL-LPT-0590`) was stolen from his vehicle overnight. While his primary laptop was returned and operational, he requested immediate action to prevent unauthorized access to the corporate network via the stolen machine.

## Diagnostic Steps
1. Reviewed incident **INC8276998** under category **Identity > Computer accounts** (`Service: Active Directory`, `Service Desk Tier 1`).
2. Verified the stolen asset hostname (`NL-LPT-0590`) from the requester's report.
3. Opened **Active Directory** and searched for computer object **`NL-LPT-0590`**, confirming it was still active in the domain and needed immediate disabling to block domain authentication and network access.

## Root Cause
Physical theft of domain-joined loaner workstation `NL-LPT-0590` required immediate deactivation of its Active Directory computer account to revoke domain trust and prevent unauthorized network logins.

## Resolution Steps
1. Opened **Active Directory** (`Corp` domain console).
2. Searched for computer object **`NL-LPT-0590`**.
3. Opened the computer object properties/actions and **Disabled** the account (`NL-LPT-0590`), revoking its ability to authenticate against the domain.
4. Verified that `NL-LPT-0590` displayed a **Disabled** status in Active Directory.
5. Messaged the user (**Henry Liu**) to confirm the stolen laptop had been blocked from the corporate network.

## Verification
Confirmed in Active Directory that computer object `NL-LPT-0590` is **Disabled**, documented the containment action in resolution notes, and closed ticket `INC8276998`.
