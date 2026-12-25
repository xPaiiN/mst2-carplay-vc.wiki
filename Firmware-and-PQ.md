## H29.319 vs H29.344: the BAPString problem

`de.vw.mib.bap.datatypes.BAPString.setContent(String)` and `setContent(BAPString)` exist in both firmware families, but the return type differs:

| Family | Return type |
|---|---|
| one family | `void` |
| the other family | `BAPString` (returns `this`, builder style) |

The JVM links a call by name and full descriptor, return type included. A class compiled against one family contains `setContent(Ljava/lang/String;)V`, the other family only has `setContent(Ljava/lang/String;)Lde/vw/mib/bap/datatypes/BAPString;`. The call throws `NoSuchMethodError` at runtime. In v1 that error happened inside the BAP media functions, which took the media system down: CarPlay stuck on "Detecting" or "Connecting" while audio was playing, no source change possible.

`BapStr` avoids any direct call. On first use it looks up both `setContent` methods by name and parameter type with `getMethod`, checks the return type and calls them with `Method.invoke`. The result is written to `/ramdisk/carplayvc/cpvc-compat` (`setContent=void`, `setContent=builder` or `setContent=missing`) and shown by `Status`. Every shadow class uses `BapStr.set(...)` instead of `setContent(...)`, and the build checks that no shadow class contains a direct `setContent` call anymore.

## PQ units

PQ head units drive a small display in the middle of the cluster through the PQ BAP stack (`de.vw.mib.bap.mqbpq`). Some PQ cars have an MQB style cluster and use the MQB stack instead. The patch fills both, so whichever stack is active gets the data.

**The PQ shadow.** `mqbpq.audiosd.functions.CurrentStationInfo` is the stock class with one branch changed: `setBapCurrentStationInfoInfoTextsForMirrorLink`, case 2 (CarPlay). Stock writes "Apple CarPlay" there. The shadow calls `setCarPlayTrack`, which writes the three PQ info lines:

| PQ field | Content |
|---|---|
| `infotext_1` | artist |
| `infotext_2` | title |
| `infotext_3` | album |

Everything else is stock: radio, media, Bluetooth audio, TV and all other branches. No progress line (the PQ display has no fourth line) and no cover (no picture field).

**Build check.** The build compares the compiled shadow with the stock class of H29.344 and of a PQ unit on H29.319, method by method, as bytecode token streams. Every stock method must produce the same instructions in the same order. The only allowed differences are the new CarPlay branch, the `BapStr` calls and the leftover descriptor string of the removed direct call. If anything else differs, the build fails.

**Refresh.** `triggerPqRefresh()` calls `process(-1)` on the PQ `CurrentStationInfo.INSTANCE`, but only when the content changed: the key is "attached" plus title, artist and album. The call runs as an ASL job, like the attach. If the ASL task is not there yet, the key is reset, so the next tick tries again. The first time a PQ instance exists, the quiet log gets `pq stack active`. On a ZR unit with a Virtual Cockpit the PQ stack never starts, so this line never shows up there.

**Status.** PQ support is checked against dumps of real PQ units (H29.319.93 and H29.319.76). PQ on H29.319.120 and PQ in CN are checked against firmware packages: the PQ class is the same on H29.319.93 and H29.319.76 and differs on H29.344 only in the `setContent` descriptor.
