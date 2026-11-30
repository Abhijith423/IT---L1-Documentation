# SOP-008: Network Printer Remote UI Queue Recovery — Paused Jobs (`INC8999722`)

## Issue Symptom
User (**Carlos Mendez**) reported that multiple print jobs on **Northline PrintStation C33** (`10.10.10.92`) were stuck in a **Paused** state following a brief network/power outage, preventing documents from printing.

## Diagnostic Steps
1. Connected remotely to workstation `NL-DSK-0195` and opened **Atar Browser**.
2. Accessed the network printer's **Web Based Management (Remote UI)** portal at `https://10.10.10.92`.
3. Navigated to **Job management** and confirmed that two active jobs (`Onboarding-Pack.docx` for Carlos Mendez and `Floor-Plan-Rev3.pdf` for Maya Chen) were held in a **Paused** state.

## Root Cause
A brief service interruption caused the network printer's internal job queue to automatically pause pending print jobs, requiring manual resumption via the device's Remote UI.

## Resolution Steps
1. Logged into **Northline PrintStation C33 — Web Based Management** (`https://10.10.10.92`).
2. Opened the **Job management** tab.
3. Resumed both paused print jobs (`Onboarding-Pack.docx` and `Floor-Plan-Rev3.pdf`), verifying their status switched from **Paused** to **printing**.
4. Opened **Printers & scanners** on the local workstation and sent a **Windows Printer Test Page** to verify end-to-end communication.
5. Confirmed in the Remote UI **Job management** log that the test pages registered as **completed**.

## Verification
Verified both in Windows **Printers & scanners** and on the printer's Remote UI portal that queued jobs resumed printing cleanly and notified Carlos before closing `INC8999722`.
