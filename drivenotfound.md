# P: Drive "Network Path Was Not Found" – Marcus

## Situation

Marcus reported that his **P: drive** showed a **red cross** and the error **"The network path was not found"** since the weekend.

**Other people on his team could get to the same files**, and Marcus had **not changed anything**.

## Diagnosis

Since teammates could reach the same files, the file server and share were healthy — the problem was **specific to Marcus's mapped drive connection**. Common causes for a single user losing a mapped drive over a weekend:

- **Stale cached credentials** after a password change or expiry
- **Mapped drive not reconnecting** at logon (e.g. disconnected session, VPN not connected at logon)
- **Drive mapped to an old server name/IP** after a server change
- **Network location** (e.g. working remotely without VPN when the drive was mapped)
- **Offline files / sync** holding a stale state

## Resolution Steps

1. Confirmed other team members could access the same share — ruling out a server-side problem.
2. Checked the **P: drive mapping** and its target path.
3. Checked **Windows Credential Manager** for stale credentials for the file server.
4. Cleared/re-entered the **credential** as needed.
5. **Reconnected the P: drive** to the correct path.
6. Confirmed the drive opened and the red cross cleared.
7. Verified with Marcus that he could access his files.

## Outcome

- P: drive reconnected successfully.
- "Network path was not found" error cleared.
- Marcus can access the same files as his team.
- Issue confirmed fixed.

## Notes

- Because **teammates were unaffected**, the issue was local to Marcus's mapping/credentials, not the file server.
- Mapped drives often fail after a weekend if **credentials changed** or the **VPN wasn't connected at logon**.
- If this recurs, check **Credential Manager** and the **drive's target path** first.
- Related: see the **Amara mapped drive credential** ticket — cached credentials caused a similar failure there.
