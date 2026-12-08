# USB Stick Not Appearing in File Explorer – Fatima

## Situation

Fatima reported that when she plugs in her **SAMSUNG_BAR USB stick**, Windows makes the **"device connected" sound**, but the stick **never shows up in File Explorer**.

**Other people's USB sticks behaved the same way on her PC**, but the stick **worked fine on a colleague's computer**.

## Diagnosis

The stick was detected (hence the connection sound) and worked on another machine, so it was **not a faulty stick**. Other sticks also failing on Fatima's PC confirmed the problem was **on her PC**, not the USB device.

The stick not appearing in File Explorer despite being detected points to a **drive letter / path mapping problem** — Windows was not assigning a visible drive letter, or the device was not being mounted to a location File Explorer shows.

## Resolution Steps

1. Confirmed the stick was detected (connection sound) and worked on another PC.
2. Confirmed other sticks also failed on Fatima's PC — isolating the fault to the PC.
3. Investigated the drive letter assignment / mount path for the USB device.
4. Corrected the **path** so the device mounted to a visible drive letter.
5. Used **`net use`** in a **terminal** to map/confirm the connection path.
6. Confirmed the USB stick now appears in File Explorer.
7. Verified with Fatima that she could open and use the files on the stick.

## Outcome

- USB stick now appears in File Explorer.
- Other USB sticks also work correctly on Fatima's PC.
- Issue confirmed fixed.

## Notes

- The **connection sound** proved the device was detected — the problem was **where it was mounted**, not whether it was recognised.
- The stick working on **another PC** ruled out a faulty USB device.
- Other sticks failing on the **same PC** confirmed a **local configuration** issue.
- If this recurs, check **Disk Management** for the device without a drive letter, and check for **conflicting mappings** (`net use`) that may be occupying the expected drive letter.
