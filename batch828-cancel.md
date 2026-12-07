# Cancelled Batch Still Active / Lock File Remains – Batch 828

## Situation

Batch **828** was cancelled in the **shipment handoff tool**, but the problems persisted:

- The **processor was still busy**
- The handoff folder in **Documents** still contained `batch-828.lock`
- Retrying reported that the batch was **already active**
- The **completed receipt** in the same folder **belonged to another batch**

## Diagnosis

The batch was cancelled in the tool's UI, but the **cancellation did not complete** — the processing job was still running, and the **lock file** (`batch-828.lock`) was left behind. The lock file caused the retry to report the batch as **already active**, since the tool treats the presence of the lock as a running batch.

The completed receipt from **another batch** in the same folder was a **red herring** — it was not evidence that batch 828 had completed, and should not have been relied on as a status indicator.

## Resolution Steps

1. Confirmed the batch had been cancelled in the tool but the processor was still busy.
2. Verified the **processor** still had batch 828 running.
3. **Stopped the stuck processor** for batch 828.
4. Confirmed the processor was no longer busy.
5. Removed the **stale lock file** `batch-828.lock` from the handoff folder.
6. Retried the batch and confirmed it was **no longer reported as active**.
7. Confirmed the completed receipt belonged to **another batch** and was left untouched.

## Outcome

- Stuck processor stopped and no longer busy.
- Stale `batch-828.lock` removed.
- Retry no longer reports the batch as already active.
- Batch 828 can be resubmitted.
- Issue confirmed fixed.

## Notes

- **Cancelling in the tool does not always stop the processor** — check that the processing job has actually ended, not just that the UI shows cancelled.
- A **leftover `.lock` file** will block retries by making the tool think the batch is still running — remove it only once the processor is confirmed stopped.
- **Receipts in the handoff folder may belong to other batches** — always match the receipt to the batch number before using it as evidence of completion.
- If this recurs, check the **processor queue** and the **handoff folder for stale lock files** as the first steps.
