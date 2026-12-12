# UVK1-RxJa Overlay RX Apps

This RxJa source enables the F4HWN overlay-app loader while preserving the Japanese resource image.

## External SPI flash layout

- Overlay app slots: `0x102000` through `0x121FFF`
- Slot size: `0x2000` (8 KiB)
- Slot count: **16** (slot IDs `0` through `15`)
- Japanese resources: `0x122000` through `0x14BFFF`

Do not increase `APP_SLOT_COUNT` beyond 16 for this RxJa build. The app installer/eraser must never write to or erase the Japanese resource area.

## Receive-oriented app packages

The source tree contains independent app build scripts for these receive/decoder apps:

- `App/apps/acarsrx`
- `App/apps/aisrx`
- `App/apps/aprsrx`
- `App/apps/pocsagrx`
- `App/apps/atisrx`
- `App/apps/atisdscrx`
- `App/apps/cwdecode`
- `App/apps/sstv`
- `App/apps/sondem10`
- `App/apps/sondem20`
- `App/apps/sonders41`
- `App/apps/epirb406`
- `App/apps/scan406`

Only install apps whose operation is receive/decode-only. Do not install transmit-capable apps (for example APRS TX, APRS Digi, Beacon, CW Keyer, or KISS TNC) when maintaining a receive-only configuration.

The firmware build enables the overlay framework and menu; app binaries are built and installed separately using each app's build script and the matching UVK1 app installation workflow.


## RxJa PTT shortcut

In the receive-only RxJa build, a short PTT press on the main screen opens the
overlay-app selector. The PTT event is intercepted before the normal PTT
dispatcher, so it does not request transmission. The selector waits for the
physical PTT release before reading navigation keys. F+7 remains assigned to
the RxJa range-scan preset screen.
