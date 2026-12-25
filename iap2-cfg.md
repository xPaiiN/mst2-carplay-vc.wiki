The live config is `/tsd/var/sal/carplay/iap2.cfg`. The factory default is `/tsd/etc/sal/carplay/iap2.cfg`. The installer never copies a config over yours, it edits the live one.

**Base file.** If the live file has an `[accessory]` section, it is the base. If not (for example CarPlay was never started, so the live file does not exist yet), the factory file is used as base and the state is remembered (`iap2-original-missing` or `iap2-original-empty`), so uninstall can put the unit back exactly as it was. If neither has an `[accessory]` section, install stops (E16: connect CarPlay once first).

**Edits** (one `awk` pass, CRLF tolerant):

| Section | Edit |
|---|---|
| `[medialib]` | `enable=no` → `enable=yes` |
| `[nowplaying]` | `enable=no` → `enable=yes` |
| `[commands]` | `iap2_nowplay_set=no` → `yes`, every `iap2_medialib_*=no` → `yes` |
| `[destination]` | with navigation: `enable=yes` (section is added if missing); without: an existing `enable=yes` becomes `enable=no` |

Nothing else changes. Comments, order and unknown sections stay as they are, line ends are written as LF.

**Checks.** The new file must have exactly one `[accessory]` section and the sections `[medialib]`, `[nowplaying]`, `[commands]`, `[communications]`. After writing, the real file is checked again: media on, now playing on, `iap2_nowplay_set=yes`, no `iap2_medialib_*` left on `no`, and `[destination]` exactly as wanted.

**Backups.** Before the edit, the live file is copied to `iap2.cfg.bak` and to `backup/carplay-vc/iap2.cfg` on the sd-card. An existing backup is only accepted if it is stock. "Stock" means: valid structure and none of the options that this patch or earlier patches set. That is also how install detects that another patch already changed `iap2.cfg` (E10).
