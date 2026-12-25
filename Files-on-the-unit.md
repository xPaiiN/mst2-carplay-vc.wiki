| Path | When | What |
|---|---|---|
| `/tsd/hmi/runHMI.sh` | install | two lines added |
| `/tsd/hmi/runHMI.sh.bak` | install | stock backup |
| `/tsd/var/sal/carplay/iap2.cfg` | install | options set |
| `/tsd/var/sal/carplay/iap2.cfg.bak` | install | stock backup |
| `/tsd/hmi/HMI/jar/cpvc-bridge.jar` | install | the jar |
| `/tsd/lib/carplayvc/cpvc-cover-elf` | install | the cover helper |
| `/tsd/var/carplayvc/active`, `cpvc-variant`, `cpvc-keepalive` | install | markers (`cpvc-variant` holds `v2/<region>`) |
| `/tsd/var/carplayvc/iap2-original-missing`, `iap2-original-empty` | install, if needed | how `iap2.cfg` looked before |
| `/tsd/var/carplayvc/debug-enabled` | debug install | debug marker |
| `/tsd/etc/persistence/esd/mibstd2-carplay-vc.esd` | install | GEM menu |
| `/tsd/etc/persistence/esd/scripts/cpvc_*.sh` | install | the six scripts |
| `/ramdisk/carplayvc/` | runtime | cover, cover state, target size, compat, quiet logs, pid |
| `/dev/shmem/cpvc-*.log` | runtime, debug only | debug logs |
| `<sd>/backup/carplay-vc/` | install | sd copies of both backups |
| `<sd>/custom/report/` | refused install | report for an issue |
| `<sd>/cpvc-logs-2.0-<date>/` | Collect Logs | log record |
