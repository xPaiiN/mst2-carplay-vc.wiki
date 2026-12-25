# MST2 CarPlay VC wiki

Everything about how v2.0 works: file paths, threads, timings, edge cases. If you only want to install it, use the [README](https://github.com/xPaiiN/mst2-carplay-vc).

This wiki is generated with AI from the v2.0 source code and checked against it. The short version is right here, every page below goes into the details.

## Short version

```text
iPhone
  │  iAP2 (USB or wireless dongle)
  ▼
mm-ipod (stock, untouched)
  ├── PPS object  /pps/services/multimedia/iap2/nowplaying     title, artist, album, times, shuffle, artwork size
  ├── PPS objects /pps/services/multimedia/iap2/destination-N  "Share to External Maps" destinations
  ├── DSICarplay service                                      now playing callbacks into the HMI
  └── iAP2 trace  /dev/shmem/iap2_carplay.log                 raw iAP2 traffic, including the cover JPEG transfer
                                    │
          ┌─────────────────────────┴───────────────────────────┐
          ▼                                                     ▼
HMI (J9 java, MIBHMI.jxe + cpvc-bridge.jar)          cpvc-cover-elf (native, QNX)
  Mst2NowPlayingBridge  reads DSI + PPS                 rebuilds the JPEG from the trace
  CurrentStationInfo    fills the BAP text fields       writes /ramdisk/carplayvc/cover.jpg
  SourceState           sets the shuffle state                    │
  ActiveSource          maps CarPlay to a media source            │
  CoverArt              hands the cover to the cluster ◄──────────┘
  Mst2NaviBridge        hands destinations to the factory navi
          │
          ▼  BAP (AudioSD functions, KombiPictureServer)
Virtual Cockpit (MQB stack) or PQ cluster display (PQ stack)
```

Nothing in the firmware image is changed. The patch is one jar that the java machine loads before its own code, one small native helper for the cover, a few options in `iap2.cfg` and two lines in the HMI start script.

**What gets changed on the unit**

- `/tsd/hmi/runHMI.sh`: two lines added after the last `BOOTCLASSPATH=` line, one loads the jar, one keeps the cover helper running
- `/tsd/var/sal/carplay/iap2.cfg`: media and now playing on, `[destination]` on or off
- `/tsd/hmi/HMI/jar/cpvc-bridge.jar` and `/tsd/lib/carplayvc/cpvc-cover-elf`: the patch files
- `/tsd/var/carplayvc/`: small markers
- `/tsd/etc/persistence/esd/`: the GEM menu and its six scripts

Both edited files are backed up on the unit and on the sd-card. `cpu.conf`, `mm-ipod` and the ifs are never touched. Every file with path and time: [Files on the unit](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Files-on-the-unit).

**What is in the repo**

| Folder | What |
|---|---|
| `custom/` | the compiled package, the same as in the release zip. Copy it to the sd-card as it is |
| `custom/java/` | `cpvc-bridge.jar` and `cpvc-cover-elf`, compiled |
| `custom/greenmenu/` | GEM menu and the six scripts. Shell scripts run as they are, there is nothing to build |
| `src/java/com/mst2/` | own code, the bridge between the HMI and the cluster |
| `src/java/de/vw/` | stock classes with small changes, loaded in front of the originals |
| `src/cover/` | source of `cpvc-cover-elf`, rebuilds the cover JPEG from the iAP2 trace |
| `tools/` | `cpvc_clean_logs.py`, cleans a log folder on your PC |

**How it's built**

You don't need to build anything to install it, `custom/` and the release zip are compiled already. The build follows [luka-dev/mib2q-carplay-rgi](https://github.com/luka-dev/mib2q-carplay-rgi): the HMI of the unit is converted to normal jars with [luka-dev/jxe2jar](https://github.com/luka-dev/jxe2jar), `src/java` is compiled against them at java 1.4 level and packed as `cpvc-bridge.jar`, the cover helper is plain C built with the QNX 6.5 SDK. Commands and pitfalls: [Building](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Building).

The jar is built against the HMI of my unit (H29.344.66). It fits H29.319 as well, because the one method that differs between the two firmware families is looked up at runtime. H29.319 is checked against the stock classes of real unit dumps, not in a car yet ([Firmware and PQ](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ)).

## Pages

**Install and compatibility**

- [Installer](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Installer): install, uninstall, status and the script safety rules
- [Firmware and PQ](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ): H29.319 vs H29.344 and the PQ stack
- [Known Limits](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Known-Limits): what v2.0 doesnt do
- [FAQ](https://github.com/xPaiiN/mst2-carplay-vc/wiki/FAQ): short answers

**Inside the patch**

- [Architecture](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Architecture): how the patch sits on the head unit and how it starts
- [Song Data](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Song-Data): where title, time and shuffle come from and how they reach the cluster
- [Cover Art](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Cover-Art): how the JPEG gets from the iPhone into the cluster
- [Source Types](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Source-Types): why CarPlay is shown as USB and how the cover got into the middle
- [Share to External Maps](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Share-to-External-Maps): destinations into the factory navi
- [iap2 cfg](https://github.com/xPaiiN/mst2-carplay-vc/wiki/iap2-cfg): every option the patch sets

**Problems and logs**

- [Debugging](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Debugging): debug install, Collect Logs, cleaning logs for an issue
- [Logs](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Logs): what is logged, what is private, the cleaner
- [Files on the unit](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Files-on-the-unit): the files the patch writes, with path and time

**Development**

- [Building](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Building): toolchain and how to build it yourself, not needed to install
- [Testing](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Testing): how it was tested
- [v1 vs v2](https://github.com/xPaiiN/mst2-carplay-vc/wiki/v1-vs-v2): what changed technically

**Beyond v2.0**

- [Wireless CarPlay](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Wireless-CarPlay): how it works, what runs in my car, what is still open
- [What Comes Next](https://github.com/xPaiiN/mst2-carplay-vc/wiki/What-Comes-Next): what already runs in my car and may come later, with pictures
