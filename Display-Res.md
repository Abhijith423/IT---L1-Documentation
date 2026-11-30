# SOP-011: Windows Display Resolution Configuration for Conference Projector (`INC8859730`)

## Issue Symptom
User (**Carlos**) reported that text appeared oversized and blurry when preparing to connect his Windows workstation to the conference room projector for an upcoming presentation.

## Diagnostic Steps
1. Connected remotely to Carlos's Windows workstation.
2. Opened Windows **Settings > System > Display** and inspected the active **Display resolution** and **Scale** settings.
3. Identified that the workstation display resolution was set below native Full HD (`1920 x 1080`), causing low-resolution scaling and blurry text on large presentation displays.

## Root Cause
Workstation display resolution was configured to a lower, non-native resolution rather than standard `1920 x 1080` (Recommended), resulting in oversized and blurry on-screen rendering.

## Resolution Steps
1. Right-clicked the Windows desktop and selected **Display settings** (`Settings > System > Display`).
2. Located the **Display resolution** dropdown under **Scale & layout**.
3. Changed the resolution to **`1920 x 1080`** (Recommended) and clicked **Keep changes** to confirm display stability.
4. Verified that desktop icons, fonts, and presentation slides rendered sharply without distortion.
5. Contacted the user (**Carlos**) via chat to verify display clarity before his presentation.

## Verification
Confirmed with the user that blurry and oversized text was resolved at `1920 x 1080`, documented the resolution notes, and closed ticket `INC8859730`.
