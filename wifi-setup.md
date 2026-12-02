# Connecting to the NL-Scanners Wi-Fi Network

## Situation

While working stock counts, the laptop needed to connect to the same wireless network used by the barcode scanners — **NL-Scanners** — so live counts could be seen as they came in.

The network wasn't appearing in the list of available networks on the laptop, even after turning Wi-Fi off and on. The normal office Wi-Fi was working fine.

## Details Provided by Warehouse Supervisor

| Item | Value |
|------|-------|
| Network name (SSID) | `NL-Scanners` |
| Network key | `Scan-Pallet-3719` |
| Source of key | Card in the comms cabinet |

## Resolution Steps

Since the network did not appear in the list of available networks, it was added manually:

1. Open **Network and Internet settings** on the laptop.
2. Choose **Add a new network** / **Add a Wi-Fi network manually**.
3. Enter the following details:

   | Field | Value |
   |-------|-------|
   | Network name | `NL-Scanners` |
   | Security type | `WPA2` |
   | Network key | `Scan-Pallet-3719` |

4. Confirm the details and save the network.
5. Verify with the warehouse supervisor that the network was working.
6. The laptop connected to **NL-Scanners** successfully.

## Outcome

- Laptop successfully connected to the `NL-Scanners` network.
- Connection confirmed working by the warehouse supervisor.
- Live stock counts visible on the laptop.

## Notes

- The hidden network was not broadcasting its SSID, which is why it didn't appear in the available networks list.
- Manual entry of the SSID, security type, and key resolved the issue.
