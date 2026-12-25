**Enabling the button.** iOS only shows "Share to External Maps" (or "Share to car") in map apps when the accessory says it accepts destinations. That is the `[destination]` section of `iap2.cfg` with `enable=yes`. The installer sets it only on ZR units with factory navigation in EU and NA (see [The installer in detail](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Installer#the-installer-in-detail)).

**Receiving.** When you tap the button, the iAP2 stack writes a PPS object `/pps/services/multimedia/iap2/destination-<n>` with coordinates and a name.

**Handing off.** `Mst2NaviBridge` starts its thread `cpvc-w05` from the `NavigationHandler` shadow and waits 20 s after HMI start. Then every 500 ms:

1. find the `destination-<n>` object with the highest number
2. parse `UniqueIdentifier`, `DisplayName`, `Latitude`, `Longitude` (JSON or PPS style)
3. if the coordinates or the id changed and the last hand-off is more than 3 s ago, queue a hand-off job on the ASL task

The job takes the stock navigation services from the CarPlay target, checks that the service is available, builds one `de.vw.mib.asl.api.navigation.NavAddress` (latitude, longitude, name) and calls `startGuidance(addresses, true, 7)`. The factory navigation then starts route guidance to that address. It is a one-time hand-off, there is no continuous guidance from CarPlay.

**Why not everywhere.**

- no factory navigation (`STD2Plus_*`): nothing to hand off to
- CN: enabling destinations caused a black CarPlay screen on CN units
- PQ and unknown unit type: not checked, so off to be safe (coming in a later update)
