v2.0 is a rebuild, not an update. The idea stayed the same (a small jar in front of `MIBHMI.jxe`, a native helper for the cover, `iap2.cfg` and `runHMI.sh` as the only edited files), everything around it changed.

| Topic | v1 | v2.0 |
|---|---|---|
| Package | 7 zips, one per variant and region, two install methods | one zip, one `custom/` folder |
| Jar | `mst2-carplay-vc-<variant>-<region>-v<N>.jar`, you pick the right one | `cpvc-bridge.jar`, the same on every unit |
| Unit detection | only units with factory navi | variant from `runHMI.sh` plus the train name, see [Unit detection](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Installer#unit-detection) |
| Firmware check | none, "should work on all firmwares" | list of checked HMI versions, unknown ones stop and write a report |
| `BAPString.setContent` | linked at compile time, crashes on the other firmware family | looked up at runtime, see [H29.319 vs H29.344: the BAPString problem](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ#h29319-vs-h29344-the-bapstring-problem) |
| Cluster stacks | MQB only | MQB and PQ, see [PQ units](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ#pq-units) |
| Threads | attach and cover push from the patch's own threads | attach, listener and cover push queued on the ASL task, see [Startup and attach](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Architecture#startup-and-attach) |
| Cover helper | `cpvc-cover-bridge` | `cpvc-cover-elf`, refreshed every 20 s, sent again after a source change |
| Progress | time only | time and a progress bar, see [The progress line](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Song-Data#the-progress-line) |
| Stale data | old song stayed after unplugging | title and time disappear after about 2 minutes |
| Scripts | `cpvc_activate`, `cpvc_deactivate`, `cpvc_status`, `cpvc_copy_logs` | `cpvc_install`, `cpvc_uninstall`, `cpvc_state`, `cpvc_logs`, shared `cpvc_lib` |
| Errors | `FAIL` lines | codes, each one says if the unit was changed, see the README |
| Rollback | manual | automatic in Install, snapshot in Uninstall, see [Steps](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Installer#steps) and [Uninstall](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Installer#uninstall) |
| `iap2.cfg` | backed up, actively reverted | back to its exact earlier state, also if it was empty or missing |
| Menu | `carplay-vc.esd` | `mibstd2-carplay-vc.esd`, the screen is still `carplay-vc` |
| Logs | raw folder | one folder on the sd-card root, plus `cpvc_clean_logs.py` on the PC |

**Why no update path?** v1 and v2.0 replace the same classes and use different file names, markers and scripts. Installing over v1 would leave two jars on the boot class path. That is why Install stops with E08 until v1 is removed with its own menu.
