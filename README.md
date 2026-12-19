# EDIDentity

Two identical monitors on a Mac keep swapping places, or only one of them works at a time? EDIDentity gives one of them its own identity.

## The problem

macOS identifies a display by its EDID: vendor, model, and a **numeric serial number**. Some monitors ship with the same numeric serial in every unit. The real, unique serial is then only in the alphanumeric field, and some displays, many TVs among them, have no alphanumeric serial at all. With two such displays, macOS cannot tell which is which. That shows up in one of two ways.

**They swap.** Every time you dock, the left and right screens may come up swapped. Swapping them back with a tool like `displayplacer` fixes the picture but changes which display is main, and Spaces gets confused: desktops end up assigned to the wrong display, and Mission Control stops accepting clicks on one screen.

**Only one works.** macOS treats the second display as the first one. As soon as the second is connected, the first freezes on its last frame and disappears from System Settings → Displays. [docs/port-targeting.md](docs/port-targeting.md) documents a case of this with two LG TVs on macOS 27.3.

## How it works

EDIDentity reads each external display's EDID, finds the target, and applies a copy of that EDID with a different numeric serial (checksum fixed). macOS then sees two distinct monitors and remembers their positions itself, so nothing ever needs swapping.

The target is named by an **id**, which is either of:

- its **alphanumeric serial**, when the EDID has one. This follows the monitor wherever it is plugged in.
- its **port**, such as `DCPEXT0`. This is the Mac's display pipeline the monitor is attached to, and it is the only handle available for displays without an alphanumeric serial.

The override uses `IOAVServiceSetVirtualEDIDMode`, a private IOKit function on Apple Silicon. It is **volatile**: nothing is written to the monitor, and the factory EDID comes back on reconnect, sleep and reboot. `edidentity watch` runs as a LaunchAgent and re-applies the override whenever that happens. It waits until the display configuration has been quiet for a few seconds, because changing a display's identity while macOS is still waking up can leave it without a Space (windows show, but no wallpaper or menu bar). If that still happens, `watch` notices, restores the factory EDID and applies the override again.

## Requirements

- Apple Silicon Mac (tested on M4 and M1 Max, macOS 27)
- Xcode Command Line Tools (`swiftc`)

## Install

```sh
swiftc -O Sources/main.swift -o build/edidentity
./build/edidentity list
```

```
macOS serials: [877350490, 877350490]
DCPEXT0  S27R35A  alphanumeric=H4UR202005  serial=877350490
DCPEXT1  S27R35A  alphanumeric=H4UR201985  serial=877350490
```

Each line is one external display: port, name, alphanumeric serial, numeric serial. Pick one of the two alphanumeric serials and install:

```sh
./scripts/install.sh H4UR201985
```

This installs `~/.local/bin/edidentity` and a LaunchAgent (`com.inextro.edidentity`) that starts at login. The display flickers once and macOS detects it as a new monitor; arrange your displays once in System Settings → Displays and macOS keeps that arrangement from then on.

By default the new numeric serial is derived from the id. Pass a second argument to choose it yourself: `./scripts/install.sh H4UR201985 201985`.

### Displays without an alphanumeric serial

When the EDID has no alphanumeric serial, `list` shows a dash, and there is nothing to tell the displays apart by except the port:

```
macOS serials: [16843009]
DCPEXT0  LG TV SSCR2  alphanumeric=-  serial=16843009  origin=(0,0)
DCPEXT1  LG TV SSCR2  alphanumeric=-  serial=16843009  origin=(0,0)
```

Two displays are connected here, but macOS lists a single serial: it is showing only one of them. Use the port as the id. It may be typed in any case.

```sh
./build/edidentity apply --target DCPEXT0     # try it once
./scripts/install.sh DCPEXT0                  # keep it applied
```

Within about ten seconds the hidden display comes up as a second monitor:

```
macOS serials: [4266208169, 16843009]
DCPEXT1  LG TV SSCR2  alphanumeric=-  serial=16843009  origin=(1920,0)
DCPEXT0  LG TV SSCR2  alphanumeric=-  serial=4266208169  origin=(0,0)
```

**Target the display macOS is not showing.** Applying the override re-enumerates that port, which takes its display offline for several seconds. If that is the only display macOS has and the MacBook's lid is closed, the Mac goes into clamshell sleep, and waking clears the override again. `list` cannot tell you which of two identical displays is the hidden one, so either:

- unplug the frozen display, run `list`, and see which port is gone; or
- apply with the lid open, so the built-in display keeps the Mac awake whichever one you pick.

If you pick the wrong one with the lid closed, nothing is lost: the Mac sleeps, and once it is awake again it is back where it started.

A port belongs to the Mac, not to the monitor. Run `list` again after changing which display is plugged in where.

### Keeping the order after reboot

Even with the override, macOS can bring the monitors up swapped after a reboot: it arranges the displays before the LaunchAgent has applied the override, and keeps that arrangement afterwards. Pass `--order` with the ids from left to right, and `watch` moves them back whenever they come up in another order:

```sh
./scripts/install.sh H4UR201985 201985 --order H4UR202005,H4UR201985
```

This moves displays, so whichever lands in the main slot becomes main, and Mission Control may show a stray desktop on the other display. Remove it in Mission Control (hover it and click ×). Because `watch` enforces the order, it also undoes any other left-to-right order you set in System Settings; reinstall without `--order` to stop that.

## Commands

An `<id>` is an alphanumeric serial or a port, as `list` prints them.

| Command | |
|---|---|
| `edidentity list` | external displays with their port, name and EDID serials |
| `edidentity apply --target <id> [--serial <n>]` | apply the override once |
| `edidentity reset --target <id>` | restore the factory EDID |
| `edidentity arrange --order <id>,<id>` | place the displays left to right in that order, once |
| `edidentity watch --target <id> [--serial <n>] [--order <ids>]` | keep running and re-apply on reconnect; with `--order`, also keep that order |

Log: `~/Library/Logs/edidentity.log`

## Uninstall

```sh
edidentity reset --target H4UR201985   # optional, reconnecting also restores it
./scripts/uninstall.sh
```

## Caveats

- Private API: a macOS update may change or remove it.
- `watch` applies at most 3 times in 2 minutes, so a display that rejects the override cannot flicker in a loop. Rearranging has the same limit.
- Each re-apply looks like a reconnect to macOS, so the target display gets a fresh Space after wake. Windows that were on it may move to the other display.
- `edidentity list` also reports displays that have no Space.
- Only the numeric serial changes. Modes, resolution and color are untouched.
- Port ids: the port a display gets was stable across a sleep and wake in testing. It has not been tested across reboots or re-cabling.
- Port ids: in testing the hidden display was found by trial and error. The two ways of finding it described above follow from how clamshell sleep works and have not been tried.
- Port ids with `watch` and the lid closed: when macOS shows only one of two identical displays, `watch` re-applies to a fixed port after every wake. If macOS ever comes back showing that port's display instead of the other one, the re-apply blanks the only display and the Mac sleeps again. This has not been observed, and `watch` with a port id has not been run across a sleep yet. If it happens, open the lid and run `./scripts/uninstall.sh`, or reinstall with the other port.

## License

MIT
