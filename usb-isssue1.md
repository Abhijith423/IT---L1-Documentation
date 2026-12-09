# USB Stick Not Appearing in File Explorer – Tyler (Lexar)

## Situation

Tyler reported that when he plugs in his **LEXAR USB stick**, Windows makes the **"device connected" sound**, but the stick **never shows up in File Explorer**.

**Other people's USB sticks behaved the same way on his PC**, but the stick **worked fine on a colleague's computer**.

## Diagnosis

The stick was detected (hence the connection sound) and worked on another machine, so it was **not a faulty stick**. Other sticks also failing on Tyler's PC confirmed the problem was **on his PC**, not the USB device.

The stick not appearing in File Explorer despite being detected pointed to a **drive letter / mount path problem** — the device was being assigned a drive letter or path that File Explorer was not showing, or was not mounted to a visible letter.

## Resolution Steps

1. Confirmed the stick was detected (connection sound) and worked on a colleague's PC.
2. Confirmed other sticks also failed on Tyler's PC — isolating the fault to the PC.
3. Opened **Disk Management**.
4. Located the USB device and its assigned drive letter (shown as **G:**).
5. **Right-clicked the G: drive** and **changed the path** to a new, valid drive letter.
6. Confirmed the USB stick now appears in File Explorer under the new drive letter.
7. Verified with Tyler that he could open and use the files on the stick.

## Outcome

- USB stick now appears in File Explorer.
- Other USB sticks also work correctly on Tyler's PC.
- Issue confirmed fixed.

## Notes

- The **connection sound** proved the device was detected — the problem was **where it was mounted**, not whether it was recognised.
- The stick working on **a colleague's PC** ruled out a faulty USB device; other sticks failing on **the same PC** confirmed a local configuration issue.
- The fix was in **Disk Management: right-click the drive → Change Drive Letter and Paths**, assigning a new letter.
- The old **G:** letter was likely conflicting with an existing mapped drive or reserved letter — check `net use` or existing mappings if this recurs.
- Related: see the **Fatima USB stick** ticket — identical symptom and fix on a different machine.
