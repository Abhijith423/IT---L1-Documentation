# Share Access Request – Erin Walsh (CS-Reports)

## Situation

Fatima (Customer Success) reported that **Erin Walsh joined the team last month** and **still can't open the weekly reports** on the **CS-Reports share**.

**Bianca (team lead) had approved** that Erin should have the **same access to the reports as Dylan Ross**.

## Resolution Steps

1. Confirmed Bianca's approval for Erin to have **the same access as Dylan Ross** to the CS-Reports share.
2. Checked **Dylan Ross's existing membership** of the relevant group for CS-Reports access.
3. Opened **Active Directory** and located **Erin Walsh's account**.
4. **Added Erin Walsh to the CS-Reports group membership**, matching Dylan Ross's access.
5. Confirmed Erin could now **open the weekly reports** on the CS-Reports share.
6. Verified with Fatima that the access was working.

## Outcome

- Erin Walsh added to the CS-Reports group membership.
- Erin now has the **same access to the reports as Dylan Ross**.
- Weekly reports open correctly.
- Issue confirmed fixed.

## Notes

- Access was granted on **Bianca's (team lead) approval**, with **Dylan Ross's access used as the model** — a good pattern: match the new user to an existing user with the right access.
- Using **group membership** rather than direct folder permissions is the correct approach — it keeps access manageable and auditable.
- **Erin joined last month** — the access gap had persisted for weeks; worth checking whether **new starters' share access** is part of the onboarding checklist.
- If the CS-Reports access is normally granted via a **role-based group**, confirm Erin's role assignment includes it — otherwise this may recur for the next hire.
- Related: see the **Ezra Diallo** and **Bea Lindqvist** new-starter tickets — account provisioning; this is **share access provisioning**, a separate onboarding gap.
