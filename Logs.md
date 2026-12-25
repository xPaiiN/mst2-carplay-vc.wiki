**Normal mode** writes nothing to flash. Two small logs live in RAM and are gone after a reboot:

| File | Writer | Cap |
|---|---|---|
| `/ramdisk/carplayvc/cpvc-java.log` | java side, short events (start, compat, pq stack) | 64 KB |
| `/ramdisk/carplayvc/cpvc-cover-bridge.log` | cover helper, essential lines only | 64 KB |

**Debug mode** is the marker `/tsd/var/carplayvc/debug-enabled`, written by `Install (debug, only if asked)`. The java side reads the marker once at start, so reboot after the debug install. The cover helper checks it every 5 s. With the marker:

| File | Writer | Cap |
|---|---|---|
| `/dev/shmem/cpvc-nowplaying.log` | bridge: attach, DSI, PPS, cover handshake, BAP pushes | 2 MB |
| `/dev/shmem/cpvc-cover-bridge.log` | cover helper, full trace | 2 MB |
| `/tsd/var/carplayvc/cpvc-cover.log` | `CoverArt` pushes (`cover-push`, `keepalive-push`, `force-push`) | 1 MB |
| `/tsd/var/carplayvc/navi-bridge.log` | Share to External Maps | 256 KB |
| `/tsd/var/carplayvc/cpvc-script-output.log` | install and uninstall steps | small |

**Collect Logs** (`cpvc_logs.sh`) only reads, it never deletes or rotates anything on the unit. It creates one folder per run directly on the sd-card root: `cpvc-logs-2.0-<YYYYMMDD-HHMMSS>` (with `-<pid>` added if the name exists). Inside:

- a short summary: release, time stamp, HMI, variant, train, region, platform, tested, active, debug, compat
- the status output
- copies of `runHMI.sh`, `iap2.cfg` and their backups, the jar, the cover helper, the markers
- the RAM state files (`cpvc-compat`, `cover-current.path`, `cover-target-size`, `cover.jpg`) and the PPS now-playing object
- the patch logs from the tables above (a log rotated during the run as `.old` is not copied), the iAP2 trace, `sloginfo -t` and a listing of `/proc`

Files over 20 MB are skipped and listed. The folder name and the summary hold no VIN or serial number, but the system log and the iAP2 trace do. That is why the collector is followed by a cleaner on the PC.

### What is private in a record

Checked on real records of the test car:

| File | Private data |
|---|---|
| `logs/sloginfo.txt` | VIN (`vin=...`), serial number of the head unit (`SerNum=...`), MAC and Bluetooth addresses, IPv6 link-local addresses (they contain the MAC), dead-reckoning position (`Latitude:`/`Longitude:`), navigation lines with coordinates, the phone's name (`AirPlay session started: From=...`) |
| `logs/iap2_carplay.log` | GPS sentences (`$GPRMC`, `$GPGGA`, `$PASCD`) every few hundred ms, the phone's name and media library name, carrier, destinations and recent calls (names, numbers, coordinates), the head unit's authentication certificate, raw payload bytes |
| `files/iap2.cfg*` | Bluetooth address of the head unit (`serial=`) |

### `cpvc_clean_logs.py`

A Python 3 script for the PC (3.6 or newer, standard library only). It is in the release zip next to `README.txt` and never goes to the unit. Cleaning on the PC keeps the collector on the unit as simple as before, and a PC can afford two full passes over 20 MB of text.

```text
python cpvc_clean_logs.py <record> [<record> ...] [-o <out>] [--no-zip]
```

1. **Learn.** It reads every text file of the record and collects the private values of this unit and phone: VIN, serial numbers, MAC and Bluetooth addresses (in every spelling: `:`, `-`, upper and lower case, plain hex), the phone's name, names and numbers from the iAP2 lists, and the position from the GPS sentences and the dead-reckoning lines. Names that also appear in the unit's own `iap2.cfg` or `runHMI.sh` (accessory name, feature names) and generic labels like `Mobile` or `Home` are not treated as private.
2. **Clean.** Every line is kept, only values are replaced by placeholders like `<vin>`, `<address>`, `<pos>`, `<name>`:
   - the learned values everywhere, names as whole words
   - fixed patterns: GPS sentences, `vin=`, serial fields, MAC and 48-bit hex addresses, IPv6, phone numbers in international format, `lat`/`lon` fields, Wi-Fi keys
   - lines of the system log that come from position or navigation sources keep their time stamp and source tag, the rest of the line is replaced (they hold coordinates, street and place names); elsewhere numbers within 0.1 degree of a learned position are replaced (clock seconds are left alone)
   - in the iAP2 trace only the values of `Playback*` and `MediaItem*` fields and harmless numeric fields stay. Raw payload bytes are replaced by their length, except the cover file transfer, which is needed to debug cover problems
3. **Check.** A second pass looks for every learned value and every fixed pattern in the result. If anything is left, it prints a warning, does not create the zip, removes an older zip of that record and exits with 2. A missing or empty folder exits with 1.

Output: `<record>-clean/` with `CLEANED.txt` (what was removed, what is left) and `<record>-clean.zip`. Only the known binary files (jar, cover helper, cover image) are copied unchanged, every other file is cleaned as text, even if it contains odd bytes. Local IPv4 addresses are kept. The original record is never written to. An existing `<record>-clean/` is only replaced if it holds a `CLEANED.txt`, otherwise the cleaner leaves it alone and exits with 1.

On the test car's seven real records the cleaner left nothing that an independent search could find: no VIN, serial, address, position, phone name, contact or number.
