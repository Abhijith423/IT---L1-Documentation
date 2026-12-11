# P: Drive Red Cross After Server Move to NL-FS-02 – Mapped Drive Reconnection

## Situation

Explorer showed a **red cross on the P: drive**, and the **move notice said Projects is now on NL-FS-02**.

The **shared S: drive already worked**, and the user **needed both drives available at sign-in**.

## Diagnosis

The P: drive was **still mapped to the old server location** — the move notice confirmed **Projects had been relocated to NL-FS-02**, but the user's drive mapping had not been updated to the new server.

Since the **S: drive worked**, the network and credentials were fine — the issue was specific to the **P: drive mapping pointing at the old location**.

## Resolution Steps

1. Confirmed the **move notice**: Projects is now on **NL-FS-02**.
2. Confirmed the **S: drive worked** — ruling out network and credential problems.
3. Opened a **Command Prompt**.
4. Removed the stale P: drive mapping and re-mapped it to the new location using `net use`:

   ```cmd
   net use P: /delete
   net use P: \\NL-FS-02\Projects /persistent:yes
