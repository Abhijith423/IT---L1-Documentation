# SOP-013: Windows Clipboard & Copy/Paste Failure Resolution (`INC8551602`)

## Issue Symptom
User (**Devon**) reported that system-wide copy and paste functionality (`Ctrl + C`, right-click Copy, and drag-and-drop between folders) had completely stopped responding across all Windows applications, including spreadsheets, web browsers, and File Explorer.

## Diagnostic Steps
1. Connected remotely to Devon's Windows workstation.
2. Tested file copy/paste behavior inside **File Explorer**, confirming that clipboard operations failed to register across the Windows Shell.
3. Identified a hung Windows Shell (`explorer.exe`) / stuck clipboard buffer blocking system-wide clipboard events.

## Root Cause
A stalled **Windows Explorer** shell process (`explorer.exe`) and corrupted clipboard memory buffer prevented Windows from capturing and pasting clipboard data across applications.

## Resolution Steps
1. Opened **Task Manager** (`Ctrl + Shift + Esc`) on the affected workstation.
2. Located **Windows Explorer** under running processes, right-clicked it, and selected **Restart** to reload the Windows desktop shell.
3. Opened **Command Prompt** (`cmd`) and cleared the stuck clipboard memory buffer using:
   ```cmd
   echo off | clip
   ```
4. Re-tested copy and paste operations (`Ctrl + C` / `Ctrl + V`) in File Explorer and applications to verify recovery.
5. Messaged the user (**Devon**) via chat to test copy/paste functionality on his end.

## Verification
Confirmed with Devon via chat that copy and paste worked properly across all applications, documented the resolution notes, and closed ticket `INC8551602`.
