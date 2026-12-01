# SOP-021: IT Asset Fulfillment — Damaged Laptop Loaner Replacement & Shipment (`INC8000858`)

## Issue Symptom
User (**Ravi Patel**, Finance) reported that his assigned corporate laptop (`NL-L0633`) sustained physical damage and was no longer safe to use, requesting a replacement laptop shipped to his working location along with shipment tracking details.

## Diagnostic Steps
1. Reviewed incident **INC8000858** under category **Hardware > Device Replacement** (`Service Desk Tier 1`).
2. Checked the assigned device specifications (`Hostname: NL-L0633`) and verified the user's office/shipping location.
3. Opened the **Shipments / Asset Fulfillment** portal to locate an available shelf device of the exact same hardware model/type.

## Root Cause
Physical damage rendered primary workstation `NL-L0633` unsafe for continued operation, requiring an IT Asset Management (ITAM) loaner replacement shipment linked to the incident record.

## Resolution Steps
1. Opened **Shipments** from the **Asset and fulfillment workflow** panel in ticket **INC8000858**.
2. Selected **Loaner to user** as the shipment type and chose **Ravi Patel** as the recipient.
3. Selected an available replacement laptop of the matching hardware type from shelf inventory.
4. Linked the shipment record directly to ticket **`INC8000858`** and dispatched the shipment, generating a tracking number.
5. Messaged the user (**Ravi Patel**) with the shipment confirmation and tracking details, updated **Resolution notes**, and closed the ticket.

## Verification
Confirmed in the Shipments log that the loaner laptop was dispatched and linked to `INC8000858` with tracking details shared with the user.
