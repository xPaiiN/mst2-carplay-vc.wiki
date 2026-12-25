## The big picture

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

## The platform

**Head unit.** MIB2 Standard ("MST2") by TechniSat/Preh, ARMv7, QNX 6.5. Two hardware lines exist: ZR (MQB cars, talks to a Virtual Cockpit or an MQB cluster) and PQ (older platform cars, small display in the middle of the cluster). Delphi units and MHI2 (MIB2 High) are different platforms and are not supported.

**The HMI.** Almost the whole user interface is one java program. It runs on IBM J9 with the J2ME Foundation profile 1.1, which means java 1.4 level: no generics, no autoboxing, no `java.util.concurrent`, class file major version 48 at most. The program ships as `MIBHMI.jxe`, a J9 executable image, inside the IFS container `tsd.mibstd2.hmi.ifs`. A jxe is not a jar: it holds pre-linked J9 ROM classes. Tools like jxe2jar and JXETools turn it back into normal class files, which can then be decompiled.

**Why not rebuild the jxe.** Rebuilding means: patch classes, rebuild the jxe, repack the IFS, flash it. One mistake in that chain and the HMI does not start anymore, and there is no safe way back on the unit without console access. This patch never writes to the IFS or the jxe.

**The start script.** `/tsd/hmi/runHMI.sh` builds the J9 command line. Among other things it sets `BOOTCLASSPATH=` and finally starts `de.vw.mib.MIBMain`. The file lives on `/tsd`, which is a writable flash partition (mounted read-only by default, remounted `rw` for the install).

**Class shadowing.** J9 accepts `-Xbootclasspath/p:<jar>`, which prepends a jar to the boot class path. A class in that jar with the same fully qualified name as a class in the HMI wins, because the boot loader finds it first. That is how the patch replaces a handful of stock classes without touching the stock image. Rules that follow from this:

- a shadow class must be a complete, drop-in copy of the stock class (same name, same public and package API, same constructors), because the rest of the HMI still calls it like the original
- a shadow is built against the stock HMI jar of the same firmware family, otherwise method signatures can differ (see [H29.319 vs H29.344: the BAPString problem](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ#h29319-vs-h29344-the-bapstring-problem))
- new helper classes live in their own package (`com.mst2.carplay.*`) and cannot clash with anything

**BAP.** The HMI talks to the cluster over BAP ("Bedien- und Anzeigeprotokoll"), the VW protocol for function based data between control units. On the HMI side every BAP function is a java class with a `process(int)` method that builds a status entity and sends it. The audio functions (`audiosd`) carry source, station or track text, play state and similar. There are two BAP stacks in the same HMI: `de.vw.mib.bap.mqbab2` for MQB clusters and `de.vw.mib.bap.mqbpq` for PQ clusters. Which one is active depends on the car.

**PPS.** QNX Persistent Publish/Subscribe. Objects are files under `/pps`, the content is `key:type:value` lines. The iAP2 stack publishes now-playing data there. Reading PPS objects needs care on this unit: `cat /pps/...` from a shell can block the console, so the scripts never do that (the java side opens the object directly).

## How the patch gets loaded

The installer adds exactly two lines to `runHMI.sh`, directly after the last line that starts with `BOOTCLASSPATH=`:

```sh
BOOTCLASSPATH="$BOOTCLASSPATH -Xbootclasspath/p:$MIBJAR/cpvc-bridge.jar"
[ -x "/tsd/lib/carplayvc/cpvc-cover-elf" ] && ( while [ -f "/tsd/var/carplayvc/cpvc-keepalive" ]; do "/tsd/lib/carplayvc/cpvc-cover-elf" </dev/null >/dev/null 2>&1; sleep 10; done ) </dev/null >/dev/null 2>&1 &
```

Line 1 appends the jar to the existing boot class path, so whatever other patches put there stays as it is. `$MIBJAR` is the stock variable that points to `/tsd/hmi/HMI/jar`.

Line 2 starts a small background loop that runs the cover helper. If the helper exits for any reason it is started again after 10 seconds. The loop runs only as long as the marker file `/tsd/var/carplayvc/cpvc-keepalive` exists, so removing the marker stops it for good. The `[ -x ... ]` guard means a missing helper never breaks the HMI start. All output goes to `/dev/null`, so the loop never writes to the console or to flash.

How the file is written:

1. remove any old patch line (`strip_runhmi`, every line that mentions `cpvc-bridge.jar` or `cpvc-cover-elf`)
2. insert the two lines after the last `BOOTCLASSPATH=` line into a temp file `runHMI.sh.cpvc-new`
3. check the temp file: not empty, has `BOOTCLASSPATH=`, has `de.vw.mib.MIBMain`, passes `sh -n`, has exactly one bridge line and one cover line
4. `mv` it over `runHMI.sh` (one rename, so the file is never half written)
5. `chmod 755`, then check the real file again

Before any of that the stock file is saved: the stripped version is checked to be stock and copied to `/tsd/hmi/runHMI.sh.bak` and to `backup/carplay-vc/runHMI.sh` on the sd-card. An existing `.bak` is never overwritten; it is only accepted if it is stock.

## What is in the jar

`cpvc-bridge.jar` holds new helper classes and shadow classes. New classes:

| Class | Job |
|---|---|
| `com.mst2.carplay.bridge.Mst2NowPlayingBridge` | the core: attach to DSICarplay, poll PPS, cache title/artist/album/times/shuffle, drive the BAP refresh, drive the cover target size |
| `com.mst2.carplay.bridge.BapStr` | writes `BAPString` fields on both firmware families via reflection |
| `com.mst2.carplay.bridge.Mst2Asl` | runs a job on the ASL task (the thread the stock services expect) |
| `com.mst2.carplay.bridge.Mst2Log` | quiet RAM log and debug logs with size caps |
| `com.mst2.carplay.navi.Mst2NaviBridge` | Share to External Maps hand-off to the factory navigation |

Shadow classes (same name as stock, stock code plus small changes):

| Shadow | Change |
|---|---|
| `de.vw.mib.asl.internal.carplay.common.CarPlayGlobalProperies` | constructor calls `Mst2NowPlayingBridge.attachOnce(hsmTarget)`. This is the hook: the class is created when the CarPlay ASL target starts (the typo "Properies" is stock) |
| `de.vw.mib.asl.internal.carplay.common.NavigationHandler` | constructor calls `Mst2NaviBridge.attachOnce(...)` |
| `de.vw.mib.bap.mqbab2.audiosd.functions.CurrentStationInfo` | when the active connection is CarPlay, fills the four text lines with title, artist, album and the progress line instead of the fixed "Apple CarPlay" text |
| `de.vw.mib.bap.mqbab2.audiosd.functions.CurrentStationInfoChinaJp` | the CN/JP subclass, built against the same parent |
| `de.vw.mib.bap.mqbab2.audiosd.functions.ActiveSource` | reports CarPlay audio as the first USB media source, and tells `CoverArt` when CarPlay audio starts or stops |
| `de.vw.mib.bap.mqbab2.audiosd.functions.SourceState` | sets the shuffle state while CarPlay audio is active and shuffle is on |
| `de.vw.mib.bap.mqbab2.audiosd.functions.CurrentStationHandle` | gives the CarPlay entry a station handle, so the cluster treats it like a media track |
| `de.vw.mib.asl.internal.kombipictureserver.usecaces.CoverArt` | pushes the cover file to the cluster picture server (the typo "usecaces" is stock) |
| `de.vw.mib.bap.mqbpq.audiosd.functions.CurrentStationInfo` | PQ stack: CarPlay text lines get artist, title, album |

All patch threads are named `cpvc-w<nn>`, so they are easy to spot in a thread dump.

## Startup and attach

The CarPlay ASL target creates `CarPlayGlobalProperies` early during HMI start. Its constructor calls `attachOnce(hsmTarget)`, which does only one thing: start the thread `cpvc-w13` and return. The constructor itself never blocks and never throws (everything is wrapped in `try/catch Throwable`), because an exception there would break CarPlay.

`cpvc-w13` then tries to attach, up to 60 times with 500 ms between tries (at least 30 seconds):

1. build an `AttachJob` and hand it to `Mst2Asl.run(job, 2000)`
2. `Mst2Asl` takes `ServiceManager.aslThreadSwitch`. If the caller is not on the ASL task, the job is queued with `enqueue()` and the caller waits up to 2 s. If the ASL task is not there yet, the result is `NO_ASL` and the loop tries again
3. on the ASL task the job gets the DSI proxy, asks it for the `DSICarplay` service, creates the stock listener adapter for `DSICarplayListener`, wraps it in a `java.lang.reflect.Proxy` (`BridgeHandler`), registers it with `addResponseListener` and subscribes with `setNotification` for the now-playing attributes

Why the ASL task: the DSI proxy and its adapter factory are not thread safe. Calling them from a foreign thread at boot can race with the stock CarPlay target while it registers itself. On some boots that left CarPlay Full Link stuck on "starting". Running the attach as a job on the ASL task serializes it with the stock code.

Double attach guard: a job that was queued but did not finish in time can still run later. The worker then calls `abandon()`; if the job already started, the worker waits for it instead of trying again. A second `setNotification` would double every callback.

After a successful attach (logged as `attached on attempt N` in the debug log):

- `BapStr.probe()` resolves the `setContent` signature and writes the result (see [H29.319 vs H29.344: the BAPString problem](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ#h29319-vs-h29344-the-bapstring-problem))
- the media metadata slot 0 is cleared once, so no text from before CarPlay shows up
- the PPS poller `cpvc-w15` and the BAP ticker `cpvc-w14` start
- a shutdown hook and a DSI service state listener are installed

Re-attach: when the `DSICarplay` service registers again (for example after the CarPlay stack restarted), the state listener logs `dsi-state: DSICarplay registered (ch=N) -> reattach`, clears the attach flags and runs `attachOnce` again. The same happens after 100 errors inside the callbacks (`error-threshold reached -- resetting attach`).
