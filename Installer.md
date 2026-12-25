## The installer in detail

The GEM menu and the console both run `cpvc_install.sh` (debug: `cpvc_install_debug.sh`, which runs the same script with `--debug`). All shared code is in `cpvc_lib.sh`. Install, status and uninstall send their own error output to `/dev/null`, and every script prints short lines that fit the GEM screen.

### Unit detection

| What | Source |
|---|---|
| HMI version | `VERSION=` in the first 10 lines of `/tsd/hmi/runHMI.sh` |
| variant | `# HMI Variant:` line in the same header |
| train name | `/tsd/var/persistence/.persistence.vault`, record `46924065 401 25`, 4th field |

Variant table:

| Variant | Region | Platform | Factory navi |
|---|---|---|---|
| `STD2Nav_EU` / `STD2Plus_EU` | eu | mqb | yes / no |
| `STD2Nav_NAR` / `STD2Plus_NAR` | na | mqb | yes / no |
| `STD2Nav_CHN` / `STD2Plus_CHN` | cn | mqb | yes / no |
| `STD2GPNav_CHN` | cn | mqb | yes |
| `STD2NavPQ_EU` / `STD2PlusPQ_EU` | eu | pq | yes / no |
| `STD2NavPQ_NAR` / `STD2PlusPQ_NAR` | na | pq | yes / no |
| `STD2NavPQ_CHN` / `STD2PlusPQ_CHN` | cn | pq | yes / no |
| anything else, e.g. `STD2Plus_RoA` | unknown, install stops (E02) | | |

Then the train name overrides the platform: `*_PQ_*` means PQ, `*_ZR_*` keeps it, anything else (empty, unreadable) means **unknown**. Unknown gets the same safety rules as PQ: no Share to External Maps and only HMI versions from the PQ list. What the cluster shows still depends on the unit. `Status` calls this `song info only`. Reason: some PQ units report a ZR variant in `runHMI.sh`, and some units in Asia have no train name at all.

### Firmware list

A unit is accepted if `VERSION:region` is on the list, all four H29 versions in eu, na and cn:

```text
H29.344.66:eu   H29.344.66:na   H29.344.66:cn
H29.319.120:eu  H29.319.120:na  H29.319.120:cn
H29.319.93:eu   H29.319.93:na   H29.319.93:cn
H29.319.76:eu   H29.319.76:na   H29.319.76:cn
```

PQ and unknown units also need their version on a second list ([PQ units](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Firmware-and-PQ#pq-units)). Right now it holds the same four versions:

```text
H29.344.66  H29.319.120  H29.319.93  H29.319.76
```

A unit that fails a check stops before anything is written and gets a report on the sd-card in `custom/report/`: `cpvc-report.txt` (HMI, variant, train, reason), a copy of `runHMI.sh` and a listing of `/tsd/hmi/ifs`. That is enough to add a version later.

**Share to External Maps** is wanted only if platform = mqb, factory navi = yes and region ≠ cn.

### Finding the sd-card

Candidates in this order: `$CPVC_SD_ROOT` (if set), three folders above the script, `/media/mp001`, `/media/mp000`. A candidate counts if it has `custom/java` and `custom/greenmenu/scripts`. First pass is strict: the payload has to be complete there. If no card passes, the first card with the folders is taken and the payload check reports what is missing (E07).

Payload check: `custom/java/cpvc-bridge.jar` and `custom/java/cpvc-cover-elf` not empty, the menu file contains `screen carplay-vc`, all six scripts exist and pass `sh -n`.

### Blockers

| Check | Result |
|---|---|
| v1 still installed (`mst2-carplay-vc.jar` or `cpvc-cover-bridge` in `runHMI.sh` or on disk) | E08, remove v1 with its own menu first |
| an older build of this project with other natives (`cpu.conf`, `mm-ipod`, other `cpvc-*.jar` or libs) | E09 |
| `iap2.cfg` has an unexpected format (sections missing) | E10 |
| a partial install of this patch | E11, uninstall first |
| `AAtoKombi.jar` in `runHMI.sh` | warning only, both replace the same media classes |

**Already installed.** If everything is in place and the jar and the cover helper on the card are byte-identical to the installed ones, install says so and changes nothing (with `--debug` it only switches debug logs on).

### Steps

| Step | What happens | Errors |
|---|---|---|
| 1 checking sd and unit | `runHMI.sh` valid, unit detected, firmware on the list, sd-card found, payload complete, no blockers, old leftover state folder removed | E01, E02, E05, E06, E07, E08, E09, E10, E11, E12, E13 |
| 2 backing up original files | `/tsd` remounted rw, write test, state markers, base `iap2.cfg` staged, both backups written and checked | E12, E14, E15, E16, E17, E18 |
| 3 patching iap2.cfg | edits from [iap2.cfg in detail](https://github.com/xPaiiN/mst2-carplay-vc/wiki/iap2-cfg), shows `navigation=yes` or `navigation=no`, written atomically, checked | E19, E20, E21 |
| 4 copying patch files | jar to `/tsd/hmi/HMI/jar/cpvc-bridge.jar`, helper to `/tsd/lib/carplayvc/cpvc-cover-elf`, both `chmod 755`, keepalive marker | E22, E23 |
| 5 patching runHMI.sh | build, check, `mv`, check again, see [How the patch gets loaded](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Architecture#how-the-patch-gets-loaded) | E24 |
| 6 verifying | menu and scripts copied to `/tsd/etc/persistence/esd/`, markers written, the v1 menu and its scripts removed, `/tsd` back to read-only | E25, E26 |

**Copying** always goes through `atomic_copy`: copy to `<target>.cpvc-new`, check it is not empty and has the same size as the source, then `mv`. A half written file never ends up under the real name.

**Rollback.** Each step sets a flag when it starts changing something. On any error after that, `fail()` undoes the flagged steps in reverse: menu files back from their temp copies, `runHMI.sh` from the `.bak`, `iap2.cfg` to its exact earlier state (file, empty file or no file), jar and helper removed, markers removed. The message then says either "No changes were made", "All changes were undone" or, if the undo itself failed, `Undo incomplete, the unit is partly patched.` followed by `Do not reboot the HU yet.` and `Run the uninstall script first and verify.`

### Menu

The GEM screen is `carplay-vc` in the file `/tsd/etc/persistence/esd/mibstd2-carplay-vc.esd`. GEM sorts screens by file name, so the `mibstd2-` prefix puts it next to the other toolbox entries. Menu files of earlier releases (including the v1 file `carplay-vc.esd`) are removed as the last step of a successful install. ESD files use CRLF line ends, scripts use LF.

## Uninstall

`cpvc_uninstall.sh`:

1. **checking installed patch.** Nothing installed: cleans leftovers and stops. An older build with other natives: stops (D01), use its own menu. If v1 is still active it stops with D02 and changes nothing, v1 is removed with its own menu (`Disable + Cleanup`).
2. **restoring runHMI.sh.** Takes `runHMI.sh.bak` (or the sd-card copy) only if it is stock, writes it back atomically, checks it. If no valid backup exists, the script can still remove its own two lines from the live file and check the result.
3. **restoring iap2.cfg, removing patch files.** `iap2.cfg` goes back to its exact earlier state, jar, helper and keepalive marker are removed. Removing the keepalive marker ends the cover loop at the next round.
4. **cleaning up.** Markers, the state folder, `/tsd/lib/carplayvc` and the RAM files are removed. The GEM menu stays on the unit, so you can install again. To remove the menu, run `Restore Green Engineering Menu from backup` after rebooting (the Uninstall screen calls it `Restore GEM from backup`).

Before step 2 changes anything, uninstall takes a snapshot of `runHMI.sh`, `iap2.cfg`, the patch files and the markers. If a later step fails, the snapshot is put back, so a failed uninstall leaves the unit as it was before.

Errors: D01 (older build installed), D02 (v1 installed), D04 (no valid backups), D05 (unclear how `iap2.cfg` looked before), D06/D07 (cannot write), D08 (`runHMI.sh` not restored), D09 (`iap2.cfg` not restored), D10 (patch files left), D11 (state files left). Each error says whether the unit is partly patched and whether it is safe to reboot.

## Status

`cpvc_state.sh` only reads. Lines:

| Line | Meaning |
|---|---|
| `installed` | yes or no |
| `firmware`, `train` | what detection found |
| `unit` | `ZR, region eu`, `PQ, region eu (song info only)` or `not readable (song info only)` |
| `navigation` | Share to External Maps on or off for this unit |
| `tested` | firmware on the allowed list; this does not mean it ran in a car (only H29.344.66 ZR EU did) |
| `runHMI.sh`, `iap2.cfg` | `patched`, `stock` or `not ok` |
| `backups` | where both backups are: `hu, sd`, `hu`, `sd`, `none`, or `incomplete` if only one of the two files is backed up somewhere |
| `patch files` | jar (with size) and cover helper present |
| `debug logs` | on or off |
| `compat` | `setContent=void`, `builder` or `missing` from the running HMI; right after the install `unknown (shows after the first reboot)` |
| `other patches` | v1, an older build of this project, or known conflicting patches like AAtoKombi |

The last line sums it up: patch active, not installed, or installed but not complete (then uninstall and install again).

## Script safety rules

The shell on the unit is the QNX 6.5 shell with a small set of tools. Some common tools are missing, some hang the console, some behave differently. The scripts follow strict rules:

- only these commands: `ls cp mv mount awk grep sed rm mkdir echo [ test date sleep touch chmod sh cmp sync` plus shell builtins, and `sloginfo -t` in Collect Logs only. No `wc`, `head`, `tail`, `cut`, `tr`, `stat`, `find`, `xargs`, `tee`, `cat`, `printf`, `basename`, `md5sum`, `nohup`
- file sizes come from `ls -l` through `awk`
- PPS objects are never read with `cat` from a script
- `cpu.conf`, `mm-ipod`, `bundles.properties`, the IFS and the jxe are never changed (`cpu.conf` is only read to spot older builds)
- no `LD_PRELOAD`, no replaced system binaries
- `.sh` files are LF, `.esd` files are CRLF; ESD files are never edited with `sed -i`
- every file that is replaced goes through a temp file and one `mv`
- every script passes `sh -n` before it is copied to the unit

For testing, every path in the scripts starts with `$CPVC_ROOT` (empty on the unit). Point it at a folder with a fake `/tsd`, `/media` and `/pps` tree and the scripts run on a PC without touching anything real. Remount commands are skipped when `CPVC_ROOT` is set.
