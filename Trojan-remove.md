# SOP-018: Endpoint Malware Remediation — `Trojan:Win32` Threat Removal (`INC8000856`)

## Issue Symptom
User (**Noah Williams**, Sales) reported red **Windows Security / Endpoint Protection** threat alerts, unexpected pop-ups, and acute workstation slowdown immediately after opening an attachment.

## Diagnostic Steps
1. Reviewed incident **INC8000856** under category **Security > Malware** (`Service: Windows Workstation`).
2. Connected to the affected workstation and opened **Northline Endpoint Protection** (Windows Security > Virus & threat protection).
3. Inspected **Protection history / Current threats**, identifying an active **`Trojan:Win32`** malware detection triggered by the recently opened attachment.

## Root Cause
Execution of a malicious attachment introduced a **`Trojan:Win32`** payload onto the workstation, triggering endpoint security alerts, pop-ups, and system resource degradation.

## Resolution Steps
1. Opened **Northline Endpoint Protection** on the affected workstation.
2. Located the flagged **`Trojan:Win32`** threat entry and selected **Remove** to eliminate the malicious payload from the system.
3. Initiated a **Quick Scan** via **Northline Endpoint Protection** to verify no active threats or residual Trojan components remained.
4. Verified that unexpected pop-ups ceased and workstation performance returned to normal.
5. Messaged the user (**Noah Williams**) via chat to confirm threat removal and advise against opening untrusted attachments.

## Verification
Confirmed via Quick Scan (`0 threats found`) and user verification that workstation performance and security status returned to normal, documented resolution notes, and closed ticket `INC8000856`.
