# Targeting a display by port: background

This note records why EDIDentity learned to target a display by port, what was changed, and how the change was tested. The [README](../README.md) covers day-to-day use. Read this if you want the reasoning, or if you have a similar setup and want to compare symptoms.

## Summary

Two identical LG TVs on one Mac stopped working together: connecting the second made the first freeze and vanish from System Settings. Both TVs report the same EDID, with a placeholder numeric serial and no alphanumeric serial. macOS merged them into one display.

EDIDentity already fixes identical numeric serials, but it picked its target by alphanumeric serial, which these TVs do not have. The change lets every command take a port such as `DCPEXT0` instead. With the override applied to the hidden TV, macOS showed both TVs as separate 4K displays.

## The setup

| | |
|---|---|
| Mac | MacBook Pro, M1 Max (`MacBookPro18,2`), lid always closed |
| macOS | 27.3 (26C62) |
| Dock | CalDigit Thunderbolt dock, which identifies to macOS as a TS4 with Thunderbolt firmware 39.1 |
| Displays | Two LG TVs used as monitors, both reporting the EDID name `LG TV SSCR2`, connected over USB-C. macOS drives both through its DisplayPort to HDMI path. |
| Cabling | One TV through the dock, the second on another USB-C connection |

The arrangement had worked for a long time and began failing recently. We did not pin down which macOS update changed the behaviour.

## Symptom

With one TV connected, everything works. As soon as the second TV is plugged in:

- the first TV keeps showing a static image of whatever was last on it;
- it disappears from System Settings → Displays;
- only the newly connected TV behaves as a display.

## Diagnosis

The Mac's display hardware saw both TVs the whole time. The IORegistry showed the same display on two separate external display pipelines, `DCPEXT0` and `DCPEXT1`, while WindowServer reported one display.

The EDID explains why. Its first 16 bytes are:

```
00 ff ff ff ff ff ff 00   1e 6d   cd 81   01 01 01 01
header                    vendor  model   numeric serial
```

- Bytes 12 to 15, the numeric serial, hold `01 01 01 01` (16843009). That is a placeholder, the same on every unit.
- The four descriptor blocks hold timings, range limits (`0xFD`) and the name (`0xFC`). There is no serial-number descriptor (`0xFF`), so the EDID carries no alphanumeric serial at all.

The two TVs are therefore byte-for-byte identical to the Mac. When the second one appears, macOS takes it for the first one and moves the display over to the new connection. The old panel is left holding its last frame.

An Apple Developer Forums thread describes the same failure with a different pair of monitors that also share the numeric serial `0x01010101`: <https://developer.apple.com/forums/thread/814201>.

### What we ruled out or set aside

- **The Mac's display limit.** An M1 Max drives more than two external displays.
- **Editing the EDID on the TV.** As far as we could find, the LG service menu can only re-flash the factory EDID for the model, which would write the same bytes back. We did not try it.
- **Dock firmware.** CalDigit lists 45.1 as the current TS4 Thunderbolt firmware and this dock is on 39.1. We did not update it, so we cannot say whether it matters. It would not change what the TVs report.
- **A hardware EDID emulator** on one TV would also work. We did not need one.

## Why EDIDentity could not be used as it was

EDIDentity rewrites the numeric serial in a copy of the EDID and applies it as a volatile override, which is exactly the fix needed. But every command found its target with `--target <alphanumeric serial>`. For these TVs `list` printed a dash in that column for both, and nothing could match.

## What changed

All changes are on the branch `feat/target-by-port`.

`Sources/main.swift`

- Each display now carries a `port`, read from the IORegistry path of its AV service. The path contains the display pipeline's name, and `portName()` extracts the `DCPEXT<n>` part.
- `--target` and `--order` take an **id**: an alphanumeric serial or a port. `Display.matches()` checks both, and `findTarget()` and `arrangement()` use it.
- `canonical()` upper-cases a port typed in another case. The default numeric serial is a hash of the id, so without this `dcpext0` and `DCPEXT0` would give the same display two different serials.
- `list` prints the port as the first column.
- The usage text describes ids.

`scripts/install.sh`, `scripts/uninstall.sh`

- Usage text and comments say `<id>`. Behaviour is unchanged: the first argument is passed to `watch --target` as before.

`README.md`

- Describes the second failure mode, ids and ports, the hidden-display rule and the new caveats.

Nothing changed in how the override is built or applied, in `watch`'s timing and retry limits, or in the LaunchAgent. Targeting by alphanumeric serial works as before.

## How to use it on a setup like this

1. Build it and list the displays.

   ```sh
   swiftc -O Sources/main.swift -o build/edidentity
   ./build/edidentity list
   ```

   ```
   macOS serials: [16843009]
   DCPEXT0  LG TV SSCR2  alphanumeric=-  serial=16843009  origin=(0,0)
   DCPEXT1  LG TV SSCR2  alphanumeric=-  serial=16843009  origin=(0,0)
   ```

   Two displays, one serial in the first line: macOS is showing only one of them.

2. Apply the override once to the TV macOS is **not** showing. Here that was `DCPEXT0`.

   ```sh
   ./build/edidentity apply --target DCPEXT0
   ```

   ```
   apply DCPEXT0: serial 16843009 -> 4266208169: 0x0
   ```

3. Wait about ten seconds and list again. Both TVs should be there with different serials. Arrange them in System Settings → Displays.

4. The override lasts until the next reconnect, sleep or reboot. To have it re-applied automatically, install the LaunchAgent with the same id:

   ```sh
   ./scripts/install.sh DCPEXT0
   ```

5. To undo: `./build/edidentity reset --target DCPEXT0` restores the factory EDID at once, and `./scripts/uninstall.sh` removes the LaunchAgent and the installed binary.

## What happened in testing

Both attempts were a single `apply` on 19 December 2026, lid closed.

### First attempt: the wrong TV

We applied to `DCPEXT1` without knowing which TV macOS was showing. It was that one.

| Time | Event |
|---|---|
| 12:01:57 | Driver logs virtual EDID mode enabled on `DCPEXT1` and re-enumerates the port. macOS reports the display turned off. |
| 12:01:57.8 | The TV is back on the port at 3840 x 2160, but WindowServer has not brought it up yet. |
| 12:02:02 | The Mac enters sleep. The power log gives the reason as `Clamshell Sleep`. |
| 12:02:08 | Dark wake. |
| 12:02:25 | Full wake. The driver reads the EDID on both ports with virtual mode off: the override is gone. |

After the wake both TVs had the factory serial again and macOS showed one display, exactly as before. Nothing needed cleaning up.

The lesson is the hidden-display rule in the README. Re-enumerating a port takes its display away for several seconds. With the lid closed and no other display, that is long enough for the Mac to sleep, and sleep clears the override.

### Second attempt: the hidden TV

We applied to `DCPEXT0`.

- The command returned `0x0`.
- Five seconds later macOS still listed one serial. Ten seconds later it listed two: `[4266208169, 16843009]`.
- System Information showed two `LG TV SSCR2` displays, both online at 3840 x 2160.
- The power log showed no sleep.

A `list` run some time later showed both TVs still separate, in a new arrangement that had been set in System Settings in the meantime.

## Not yet tested

- **`watch` with a port id.** Only one-off `apply` was run. The LaunchAgent has not been installed on this setup, so re-applying after wake and after reboot is unverified.
- **Which TV macOS shows after a wake.** `watch` re-applies to a fixed port. That is safe only while macOS keeps showing the other TV when the two merge. If it ever shows the target's TV instead, the re-apply would blank the only display with the lid closed and the Mac would sleep again, possibly on every wake. Recovery is to open the lid and uninstall or switch ports. We reasoned this out and did not observe it.
- **Port stability.** `DCPEXT0` and `DCPEXT1` kept their TVs across the one sleep and wake above. Reboots, re-plugging in a different order, and moving a TV to another connector were not tried.
- **Finding the hidden TV without trial and error.** The README suggests unplugging the frozen TV to see which port disappears, or applying with the lid open. Both follow from the mechanism and neither was tried.
- **`--order` with port ids.** The code path is shared with alphanumeric serials, but it was not exercised.
- **Other Macs and macOS versions.** One machine only.
