# SOP-005: Approved Software Provisioning on Ubuntu Workstation (`INC6630995`)

## Issue Symptom
User (**Maya Chen**) on Ubuntu 24.04 LTS workstation (`nl-ubu-lt-106`) requested installation of the manager-approved remote desktop client **Remmina** (`remmina`), reporting that standard installation prompted for an administrative password she did not possess.

## Diagnostic Steps
1. Verified manager approval in ticket **INC6630995** prior to installing software on the endpoint.
2. Connected remotely to workstation `nl-ubu-lt-106` and opened the Linux **Terminal**.
3. Queried the local package database to verify whether `remmina` was already installed:
   ```bash
   dpkg-query -W remmina
   ```
   *(Output: `No packages found matching remmina`)*

## Root Cause
Standard end-user accounts lack elevated `sudo` privileges required to install system-wide APT packages on corporate Ubuntu workstations.

## Resolution Steps
1. Opened **Terminal** on `nl-ubu-lt-106` with administrative elevation.
2. Installed the approved `remmina` package via APT:
   ```bash
   sudo apt install remmina
   ```
3. Verified package installation and version (`remmina 1.0`) using:
   ```bash
   dpkg-query -W remmina
   ```
4. Messaged the user via chat to launch the application and confirm functionality.

## Verification
User confirmed Remmina launched and operated properly on `nl-ubu-lt-106` prior to closing ticket `INC6630995`.
