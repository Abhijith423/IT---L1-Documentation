# Company Sites "Address Cannot Be Found" After Power Interruption – Aisha (Customer Success)

## Situation

Aisha from Customer Success reported that, since IT restored the office connection after the **power interruption**, **company sites still said their address could not be found** on her PC. She needed the **intranet forms**.

**Public websites opened normally**, and the **colleague next to her could open the same company pages**. **Closing and reopening the browser did not help**.

Aisha asked that her **working connection and saved Wi-Fi networks be left alone**.

## Diagnosis

Public websites working and a colleague opening the same company pages confirmed the **network, internet and company sites were fine** — the problem was **local to Aisha's PC**.

The company sites failing with "address cannot be found" while public sites work points to a **DNS resolution problem** on the machine — specifically a **stale DNS cache** left from before the power interruption. Closing and reopening the browser does not clear the OS-level DNS cache, which is why it didn't help.

## Resolution Steps

1. Confirmed public websites worked and a colleague could open the same company pages — ruling out the network and the sites.
2. Confirmed the issue was local to Aisha's PC and persisted after reopening the browser.
3. Opened a Command Prompt.
4. Reviewed the DNS cache:

   ```cmd
   ipconfig /displaydns
