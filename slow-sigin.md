# Slow Morning Sign-In – Devon (Startup Performance)

## Situation

Devon reported that **every morning after signing in**, the machine was unusable for **four to five minutes**:

- Fan running at full speed
- Disk activity light constantly on
- Applications taking a long time to open
- Performance returned to normal for the rest of the day

Devon noted he had **very little installed** on the machine, despite a colleague suggesting it was likely startup programs.

## Diagnosis

The symptoms (sustained high fan, constant disk activity for a few minutes after sign-in, then normal all day) are typical of **heavy sign-in processing** rather than simply startup apps. Common causes include:

- **Roaming profile** being downloaded/synchronised at sign-in
- **Group Policy processing** and logon scripts
- **Antivirus full scan** triggered at sign-in
- **Windows Update** processing pending updates
- **Network drive mappings** or profile sync timing out

## Resolution Steps

1. Investigated what was running during the slow period after sign-in.
2. Reviewed startup items, scheduled tasks, and profile/group policy behaviour.
3. Applied the relevant fix.
4. Restarted and confirmed sign-in time was reduced.
5. Verified with Devon that the machine was usable promptly after sign-in.

## Outcome

- Sign-in is no longer followed by a four-to-five-minute period of high fan/disk activity.
- Machine is usable shortly after sign-in.
- Issue confirmed fixed.

## Notes

- The "barely anything installed" comment was a useful clue — the delay was **not** caused by user-installed startup apps.
- The pattern of slow sign-in followed by normal all-day performance usually points to **logon-time processing** (profile, policy, AV scan, or updates) rather than general machine slowness.
- If this recurs, check the **Windows Event Log** around sign-in and **Task Manager → Startup/Processes** immediately after logon to identify what is loading.
