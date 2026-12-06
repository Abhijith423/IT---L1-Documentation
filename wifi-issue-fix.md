# Laptop Won't Connect After Desk Move – Tyler (Third Floor)

## Situation

Tyler moved to a **desk on the third floor** last week. Since then his laptop **won't get on the network** — it repeatedly reports it can't connect and retries over and over.

Tyler suspected the laptop was **still trying to connect to his old team's network** — previously he never had to pick a network, it just connected automatically. He noted the laptop is **not docked**, just the laptop on the desk.

## Diagnosis

The laptop had a **saved network profile for the old team's Wi-Fi** with connection priority, so it kept attempting that network (which was no longer reachable from the third floor) instead of the correct one for the new location.

Because the laptop had previously connected automatically, Tyler had no reason to know which network it should be using — the auto-connect was working off the old saved profile.

## Resolution Steps

1. Confirmed the laptop had a **saved profile for the old team's network** set as preferred.
2. Identified the **correct network for the third-floor location**.
3. Removed or deprioritised the **old team's network profile**.
4. Connected the laptop to the **correct network** and saved it.
5. Confirmed the laptop connected and retried correctly (no connection loop).
6. Verified with Tyler that the network was working at his new desk.

## Outcome

- Laptop no longer loops trying to connect to the old team's network.
- Connected to the correct network for the third-floor desk.
- Network access working at the new location.
- Issue confirmed fixed.

## Notes

- The **connection loop** was caused by the laptop retrying an **unreachable saved network** — the old team's Wi-Fi.
- Desk moves frequently cause this: the laptop keeps its old saved network profile and auto-connects to it.
- If this happens for other staff who move floors, check **Manage known networks** and remove stale profiles.
- Related: see the **Hannah auto-connect** ticket, which had the same root cause (stale saved network taking priority).
