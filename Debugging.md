> [!NOTE]
> **Only the play symbol in the cluster after a boot, no song info?** Rarely the data link between iPhone and head unit gets stuck right at the start, most likely a bug in the stock driver. CarPlay and audio keep running, but skipping or waiting wont help.
>
> Unplug USB, wait 5 seconds and plug it back in. v2.0 has no fix for this. If it happens on your unit, please open an issue.

- Open GEM
- browse to /mibstd2-toolbox/customization/carplay-vc
- `Install (debug, only if asked)`
- Reboot if everything ok
- Then reproduce the errors
- `Collect Logs`
- The logs end up in one folder directly on the sd-card: `cpvc-logs-2.0-<date>`
- Clean it on your PC before you upload it (see below)
- Create an issue here and maybe I'll look into it if I find some spare time.

Got an error code? Check [Error codes](https://github.com/xPaiiN/mst2-carplay-vc#error-codes) first, you may not need debug mode at all.

> [!WARNING]
> The raw logs contain private data: your VIN, serial numbers, Bluetooth addresses, GPS position, your phone's name and sometimes destinations or phone numbers.
>
> Don't post the raw folder. Run the cleaner from the release zip on your PC first (Python 3, nothing to install):
>
> ```text
> python cpvc_clean_logs.py E:\cpvc-logs-2.0-20260101-120000
> ```
>
> It writes `cpvc-logs-2.0-...-clean.zip` next to the folder, only that one goes into the issue. The original folder stays as it is. On Mac or Linux use `python3`. Song titles, artists and the cover stay in the zip on purpose.
>
> If it prints a WARNING, no zip is made. Don't post anything then, just open an issue and say so.

> [!NOTE]
> Without debug the patch writes no logs to the unit, it just runs. `Collect Logs` still works and copies the status, the config files, the system log, the CarPlay trace and the little RAM logs, so you can attach something to an issue anyway. Clean these too, they still hold private data.

`Status` shows what is installed, which backups exist and what the patch detected on your unit. Please add a photo of it to the issue.
