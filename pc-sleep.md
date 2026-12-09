# Training-Room PC Screen Sleep During Demonstrations

## Situation

The **training-room PC stays plugged in**, but its **screen goes black one minute into a demonstration** unless the mouse is kept moving.

The requirement is for the screen to **stay on for at least fifteen minutes while plugged in**.

## Diagnosis

The screen blanking after one minute is the **display sleep timeout** — Windows is set to turn off the display after 1 minute on AC power. Mouse movement resets the idle timer, which is why wiggling the mouse keeps it awake.

The fix was to **change the power plan's display timeout** so the screen stays on for the required 15 minutes while plugged in.

## Resolution Steps

1. Confirmed the screen blanked after **1 minute** and only mouse movement kept it on.
2. Opened a **Command Prompt**.
3. Used the `powercfg` commands to inspect and change the display timeout on AC power:

   ```cmd
   powercfg /query SCHEME_CURRENT SUB_VIDEO VIDEOIDLE
   powercfg /change monitor-timeout-ac 15
