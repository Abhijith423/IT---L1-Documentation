# Laptop Stuck on Guest Network Instead of Northline-Corp – Maya Chen

## Situation

Maya Chen reported that her laptop had **stopped staying on Northline-Corp** and kept **coming back on the guest network instead**.

**Normal websites loaded fine**, but the **intranet and file shares would not open at all**. **Everyone around her was still on the corporate network.**

## Diagnosis

The laptop was connecting to the **guest network**, which provides internet access but **no access to internal company resources**. That explains the split behaviour: normal websites work, but the intranet and file shares (internal-only) fail.

The laptop was **preferring the guest network** over Northline-Corp — likely because the **guest network profile was saved with higher priority**, or the corporate network profile was failing to connect and Windows fell back to guest.

The fact that **everyone around Maya was on the corporate network** ruled out a network-side problem — the issue was local to her laptop's saved networks/priority.

## Resolution Steps

1. Confirmed normal websites worked but intranet and file shares did not — consistent with being on the guest network.
2. Confirmed colleagues nearby were on Northline-Corp — ruling out a network-side fault.
3. Opened **Network settings → Manage known networks**.
4. Removed the **guest network** from the saved networks (or set **Northline-Corp** as the preferred network).
5. Connected the laptop to **Northline-Corp** and confirmed it stayed connected.
6. Confirmed the **intranet and file shares opened**.
7. Verified with Maya that the laptop was staying on Northline-Corp.

## Outcome

- Guest network removed/deprioritised; Northline-Corp set as preferred.
- Laptop stays on the corporate network.
- Intranet and file shares accessible again.
- Issue confirmed fixed.

## Notes

- The **guest network gives internet but blocks internal resources** — that's why websites worked and intranet/file shares didn't.
- **Everyone around her being on the corporate network** ruled out a network fault and pointed to the laptop's **saved network priority**.
- Removing the guest network from saved networks (or setting Northline-Corp as preferred) stops the laptop falling back to guest.
- If the laptop **keeps returning to guest**, check **why Northline-Corp is failing** — a weak signal, an expired credential, or a profile issue may be causing the fallback.
- Related: see the **Ravi Patel company systems unreachable** ticket — same symptom (guest network blocking internal resources), same fix.
