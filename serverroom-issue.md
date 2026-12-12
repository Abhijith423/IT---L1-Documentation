# Monitoring Lost Fourth Floor Switch – Reachable From Comms Room Only – Sam

## Situation

Sam from Infrastructure reported that **monitoring lost the fourth floor switch on Tuesday** and hadn't got it back.

**Nobody on that floor had reported anything** — they were all working normally. Sam could **reach the switch from a laptop plugged into the comms room**, but **not from the helpdesk network**.

## Diagnosis

The switch was **up and forwarding traffic** (users on the floor were working normally) and **reachable from the comms room**, but **not reachable from the helpdesk network**. That points to a **management-plane / network path problem**, not a switch failure:

- The switch itself was healthy — users were unaffected
- Reachability from the comms room but not the helpdesk network indicates the **monitoring/management path** from the helpdesk network to the switch was broken (e.g. a routing, ACL, or interface/config issue on the path)

## Resolution Steps

1. Confirmed the switch was **up** — users on the fourth floor were working normally.
2. Confirmed the switch was **reachable from the comms room** but **not from the helpdesk network**.
3. Connected to the switch via the **servers**.
4. **Enabled the required setting** using commands so the switch could be reached from the monitoring/helpdesk network.
5. Confirmed monitoring **regained the fourth floor switch**.
6. Verified the switch remained reachable and the floor was unaffected.

## Outcome

- Fourth floor switch **re-enabled/reachable from the monitoring network**.
- Monitoring regained the switch.
- Fourth floor users **unaffected throughout**.
- Issue confirmed fixed.

## Notes

- The switch was **never down** — users worked normally, and it was reachable from the comms room. The problem was the **management path** from the helpdesk network, not the switch itself.
- **Reachability from one network but not another** is the key clue — it points to a **routing/ACL/interface configuration** issue rather than a device failure.
- The fix was applied by **connecting via the servers and running the enabling commands** — record the **exact commands** if possible, so the change is reproducible and auditable.
- If this recurs, check what changed on **Tuesday** — a config change, ACL update, or routing change on the path from the helpdesk network is the likely trigger.
- Worth confirming whether the **monitoring threshold** should have alerted on this — the switch was "lost" to monitoring for days without a user report, which means monitoring is the only thing that noticed.
- Related: see the **Ravi company systems unreachable** and **intranet DNS** tickets — other cases where reachability differed by network/path.
