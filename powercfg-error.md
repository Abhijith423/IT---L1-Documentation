# Laptop Slow at Dock After Power Saver – powercfg Commands

## Situation

The user changed the laptop to **Power Saver** on a flight. Now, at the **dock**, the **preview takes noticeably longer to render**.

The studio uses **Balanced** power plan.

## Diagnosis

The laptop was still on **Power Saver**, which throttles CPU/GPU performance — causing the preview to render more slowly. The studio standard is **Balanced**, so the fix was to switch the active power plan back to Balanced.

## Resolution Steps

1. Confirmed the laptop was on **Power Saver** rather than the studio-standard **Balanced**.
2. Checked the available power plans and the current active plan using `powercfg`:

   ```cmd
   powercfg /list
   powercfg /getactivescheme
