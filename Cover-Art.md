CarPlay sends the album cover as an iAP2 file transfer. The stock firmware receives it, but there is no API in the HMI to read it. What the unit does have is the iAP2 trace in shared memory, `/dev/shmem/iap2_carplay.log`, which contains the raw transfer frames as hex.

**cpvc-cover-elf** (native, started by the loop from [How the patch gets loaded](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Architecture#how-the-patch-gets-loaded)):

- takes a pid lock (`/ramdisk/carplayvc/cpvc-cover-bridge.pid`, best effort), then waits 10 s. The start loop in `runHMI.sh` starts it one after the other, so only one copy runs
- every 2 s (1 s checks while idle, a full scan every 10th) reads the last 3 MB of the trace
- parses iAP2 file transfer frames by transfer id: setup (with the expected size), first (must contain a JPEG start `FF D8 FF Ex`), data, last (must end with `FF D9`). Up to 8 transfers are tracked in parallel; idle ones expire after 20 s
- handles the usual trace damage: frames split by other log lines, a first frame with a missing head (recovered from the JPEG anchor), truncated reads
- accepts JPEGs from 1 KB to 320 KB
- picks the finished JPEG whose size matches the **target size** (within 8 bytes)
- writes it atomically to `/ramdisk/carplayvc/cover.jpg` (temp file, `fsync`, `rename`), keeps two hard links `cover-<time>.jpg` and writes the current path to `cover-current.path`
- if no transfer matches the target for a while, it writes `NOCOVER` to `cover-current.path`

**The target size handshake.** The trace can hold several covers (next track, previous track, thumbnails). The java bridge knows the real size from PPS (`MediaItemArtworkSize`) and writes it to `/ramdisk/carplayvc/cover-target-size`. The helper only ships the JPEG of exactly that size, so the cluster never shows the cover of the wrong song. Details on the java side:

- a new size is only committed after it was stable for 2 s (track skips)
- size 0 (no artwork) for 7 s commits "no cover" by writing the sentinel `16777215`
- if the cover is still missing 10 s after a commit, the bridge writes the sentinel for 2.5 s and then the size again, which makes the helper look for the cover again ("bounce")

**CoverArt shadow.** The ticker `cpvc-w02` runs every 2 s:

- only while CarPlay audio is active and the cluster source type is one of the media types (11, 16, 18, 19)
- reads `cover-current.path`; `NOCOVER` means "send no picture"
- builds a `ResourceLocator` for the file and calls the stock `_transmitCoverArt`, which sends it through the kombi picture server to the cluster
- sends only when the path changed, plus a keepalive every 10th tick (20 s), because the cluster sometimes drops the picture
- after CarPlay audio comes back (`mst2AudioChanged(true)`) it forces a push; when CarPlay audio stops it clears the picture
- the DSI call itself runs on the ASL task of the picture server (`asl.enqueue`); the file reads stay on the ticker
