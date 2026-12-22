# b20-dash

Single-file, vanilla JavaScript dashboard for a Honeywhale B20 e-bike. It uses
Web Bluetooth and is intended for Chrome on Android over HTTPS. No build step or
framework is required.

## BLE protocol notes

These notes are based on the supplied protocol observations. Items marked
**Unconfirmed** have not been independently verified.

- Advertised device name: `LENZOD`
- Service: `0x7777`
- Notifications: `0x8888`
- Writes: `0x8877`
- Frame format: `FF 55 ID LEN DATA[LEN] CHK`
- Checksum: sum of all bytes before `CHK`, modulo 256

### Writes

- Keepalive, every two seconds: `FF 55 01 00 55`
- Headlight on: `FF 55 27 06 01 00 00 00 50 BF 91`
- Headlight off: `FF 55 27 06 00 00 00 00 50 BF 90`
- Riding mode: reuse the most recently received `0x29` data, change only
  `data[1]` to `mode + 1` (modes `0` through `4`), then frame it as ID `0x29`.

The headlight frames are copied from an official-app capture. The mode update
is the only derived command. Do not guess or fuzz commands.

### Notifications

Offsets are zero-based within the frame's `DATA` section.

| ID | Observed fields |
| --- | --- |
| `0x31` | `[0]` battery percentage; `[1..2]` voltage in millivolts (**Unconfirmed**); `[3]` temperature in °C (**Unconfirmed**) |
| `0x30` | `[0..1]` ride time in seconds (**Unconfirmed**); `[8..9]` odometer in meters (**Unconfirmed**, upper bytes/units not fully verified) |
| `0x27` | `[0]` bit 0 indicates headlight state (**Unconfirmed**) |
| `0x29` | `[1]` riding mode plus one |

Speed, trip distance, start mode, and cruise control are unknown.

## Safety and scope

- Never write to service `02f00000-0000-0000-0000-00000000fe00` (likely firmware
  update).
- Only send the captured keepalive/headlight frames and the mode update described
  above. Do not add guessed or fuzzed commands.
- No motor-lock or RGB features.
- Do not commit HCI logs or bug reports; they may contain personal data.

## Debug log

Open **Debug log** in the page to view timestamped hexadecimal BLE notification
frames and successfully written frames. The panel is closed by default.
