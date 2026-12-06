# Signature Pad Blocked by Policy – SignDesk on Office PC

## Situation

Zoe reported that she works from the **branch** and uses her **office PC remotely from her laptop** at the branch, with the **signature pad plugged into the laptop**.

Customers had been signing this way for **months** without issue. Since that morning, **SignDesk on the office PC** reported that the **pad was blocked by policy**.

## Diagnosis

The signature pad is physically connected to Zoe's **laptop**, but SignDesk runs on her **office PC** and accesses the pad via the remote session's **device redirection**. SignDesk reported "blocked by policy" — indicating a **device/policy restriction** preventing the pad from being redirected into the remote session, rather than a fault with the pad itself.

Relevant factors:

- The pad connects to the laptop, not the office PC
- The remote session must **redirect USB/HID devices** for SignDesk to see it
- Group Policy or endpoint security can **block device redirection** by class
- The change occurred **overnight**, suggesting a policy or update change rather than hardware failure

## Resolution Steps

1. Confirmed the signature pad was physically connected and working on Zoe's laptop.
2. Checked the remote session's **device redirection** settings for USB/HID devices.
3. Identified the **policy** blocking the signature pad from being redirected to the office PC.
4. Adjusted the policy / added the device to an **allowed exception** so it could be redirected.
5. Reconnected the remote session and confirmed **SignDesk could see the pad**.
6. Verified with Zoe that **customer signatures worked** as before.

## Outcome

- Signature pad no longer blocked by policy.
- SignDesk on the office PC can access the pad via the laptop again.
- Customers can sign as normal.
- Issue confirmed fixed.

## Notes

- The pad is connected to the **laptop**, so it depends on **device redirection** into the remote session — policy changes can block this without affecting the pad itself.
- Because it worked for months and broke **overnight**, a **policy or update change** is the most likely trigger — worth checking what changed.
- If this recurs, check **device redirection policy** and any **endpoint security rules** covering USB/HID devices.
