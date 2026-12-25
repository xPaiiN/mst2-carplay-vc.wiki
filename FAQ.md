**Why not patch `MIBHMI.jxe` directly?** Because a broken jxe means a dead HMI. With the boot class path the stock image stays untouched and removing two lines is enough to go back.

**Why reflection everywhere?** Two reasons. The firmware families differ in small signatures, and reflection lets one jar run on all of them. And the helper classes call into the shadows without a compile-time link, so a missing or different stock class only disables one feature instead of crashing the HMI at class load.

**Why the ASL task?** The stock services and the DSI proxy expect to be called from it. Calls from other threads worked most of the time, but rarely collided with the CarPlay start. Queuing the work on the ASL task removed that.

**Why both DSI and PPS?** DSI feeds the stock media model, PPS has the complete and timely data (times, shuffle, artwork size). Using both gives the cluster the stock behavior plus the extra data.

**Why a native helper for the cover?** The java side has no access to the iAP2 file transfer. The trace in shared memory is the only place where the JPEG is visible, and parsing a few MB of hex every 2 s is a job for C, not for J9 on this CPU.

**Does it slow down the unit?** The bridge threads sleep most of the time (250 ms to 2 s ticks) and only act on changes. The cover helper reads 3 MB of RAM every 2 s and idles in between. Nothing writes to flash in normal mode.
