# ScanDesk Cannot Reach Scanner – "Check Ethernet and Scanner Address"

## Situation

Ravi reported that **ScanDesk on his PC** showed the message **"Check Ethernet and the scanner address in Source settings"** when he tried to scan.

**People next to him could scan to the same scanner without any problem**, and the **scanner screen looked normal**.

## Diagnosis

Since colleagues could scan to the same scanner and the scanner's own screen was normal, the scanner and the network path to it were working. The problem was **local to Ravi's PC**.

The error text — "check Ethernet **and the scanner address in Source settings**" — pointed to the **scanner address configured in ScanDesk's Source settings** being wrong for his PC. ScanDesk was trying to reach the scanner at an incorrect address, so it never connected.

## Resolution Steps

1. Confirmed colleagues could scan to the same scanner — ruling out the scanner and network.
2. Confirmed the scanner's own screen looked normal.
3. Opened **ScanDesk → Source settings** on Ravi's PC.
4. Checked the **configured scanner address** and found it incorrect.
5. **Corrected the scanner address** to the correct one used by colleagues.
6. Attempted a scan and confirmed it **completed successfully**.
7. Verified with Ravi that scanning worked.

## Outcome

- Scanner address corrected in ScanDesk Source settings.
- Scans complete successfully from Ravi's PC.
- Issue confirmed fixed.

## Notes

- **Colleagues scanning successfully** was the key clue — it ruled out the scanner, its Ethernet connection and the network.
- The error message itself named the likely fix: **"the scanner address in Source settings"** — worth reading error text literally in ScanDesk cases.
- If the scanner address changes in future (e.g. new IP), **every PC's ScanDesk Source settings** will need updating — worth checking whether the scanner uses a **static IP or DHCP reservation**.
- Related: see the **Devon Canyon C5540 setup** and **printer offline after replacement** tickets — both show how a changed device address breaks clients configured with the old one.
- If other users report the same error, check whether the **scanner's address changed** and whether their ScanDesk settings need the same correction.
