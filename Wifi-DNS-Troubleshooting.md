# SOP-004: Workstation Wi-Fi Connectivity Fix — Stale Subnet Lease (`192.x.x.x` to `10.x.x.x`)

## Issue Symptom
User reported that their Windows workstation was connected to the corporate Wi-Fi network ("No Internet, secured" or webpage timeout errors) and could not access internal dashboards or external websites.

## Diagnostic Steps
1. Opened **Command Prompt** (`cmd`) on the affected workstation and ran `ipconfig /all` to inspect the wireless adapter's TCP/IP configuration.
2. Identified that the workstation was holding an incorrect **`192.x.x.x`** IPv4 lease instead of a valid corporate **`10.x.x.x`** subnet IP address, preventing communication with internal servers and gateways.

## Root Cause
The workstation's network adapter retained a stale/incorrect DHCP lease (`192.x.x.x` subnet) instead of acquiring a valid IP address from the corporate DHCP server (`10.x.x.x` subnet).

## Resolution Steps
1. Opened **Command Prompt** (`cmd`) and released the incorrect `192.x.x.x` IP lease:
   ```cmd
   ipconfig /release
   ```
2. Requested a fresh IP lease from the corporate DHCP server:
   ```cmd
   ipconfig /renew
   ```
3. Verified via `ipconfig /all` that the adapter successfully obtained a valid **`10.x.x.x`** corporate IPv4 address, Subnet Mask, Default Gateway, and DNS servers.

## Verification
Confirmed full network connectivity via `ipconfig /all` and verified with the user that internal dashboards and network services loaded normally.
