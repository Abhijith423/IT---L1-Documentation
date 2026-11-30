# SOP-010: Ubuntu Workstation Software Provisioning — GIMP (`INC6646833`)

## Issue Symptom
User (**Devon Park**, Warehouse Supervisor, Operations) on Ubuntu 24.04 LTS workstation (`nl-ubu-lt-108`) requested installation of the manager-approved image editor **GIMP** (`gimp`), reporting that local installation prompted for an administrative password.

## Diagnostic Steps
1. Verified manager approval in ticket **INC6646833** prior to installing software on the corporate endpoint.
2. Established a remote session to workstation `nl-ubu-lt-108` and opened the Linux **Terminal**.
3. Queried the local APT package database to verify whether `gimp` was already present:
   ```bash
   dpkg-query -W gimp
   ```
   *(Output: `No packages found matching gimp`)*

## Root Cause
Standard end-user accounts lack elevated `sudo` permissions required to install system-level packages on corporate Ubuntu workstations.

## Resolution Steps
1. Opened **Terminal** on `nl-ubu-lt-108` with administrative elevation.
2. Installed the approved `gimp` package via APT:
   ```bash
   sudo apt install gimp
   ```
3. Verified package installation and version (`gimp 1.0`) using:
   ```bash
   dpkg-query -W gimp
   ```
4. Contacted the user (**Devon Park**) via chat to launch GIMP and confirm functionality.

## Verification
User confirmed GIMP opened and operated properly on `nl-ubu-lt-108` prior to documenting resolution notes and closing ticket `INC6646833`.
