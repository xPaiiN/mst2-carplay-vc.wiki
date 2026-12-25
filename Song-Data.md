## Where the song data comes from

There are two sources, and the patch uses both.

**DSICarplay callbacks** (via `BridgeHandler`). Only callbacks with validity flag `1` (real data) are used:

| Callback | What the bridge does |
|---|---|
| `updateNowPlayingData(TrackData)` | writes title, artist, album and duration into the stock media metadata slot 0 (`AVDCAudioCurrentTrackInfoCollector`), sets ASL property 2781 (has detail infos), updates the track info list, caches the strings, triggers a BAP refresh |
| `updatePlaybackState(PlaybackInfo)` | ASL property 29 (playback state) |
| `updatePlayposition(int)` | ASL property 13 (position) and 14 (remaining time) |
| `updateCoverArtUrl(ResourceLocator)` | cover URL and "cover available" in slot 0 |

**PPS poller** `cpvc-w15`, every 500 ms, reads `/pps/services/multimedia/iap2/nowplaying` and parses these keys:

| PPS key | Used for |
|---|---|
| `MediaItemTitle`, `MediaItemArtist`, `MediaItemAlbumTitle` | text lines |
| `MediaItemPlaybackDurationInMilliseconds` | progress line |
| `PlaybackElapsedTimeInMilliseconds` | progress line |
| `PlaybackStatus` | `Playing` or not, for the progress prediction |
| `PlaybackShuffleMode` | anything except `Off` means shuffle on |
| `MediaItemArtworkSize` | size of the cover JPEG, used to find the right cover (see [Cover art](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Cover-Art)) |

Why both: the DSI path feeds the stock media model, which other parts of the HMI read. The PPS object is the more complete and more reliable source for times, shuffle and artwork size, and it keeps working when DSI callbacks are late. The poller only acts when the PPS content changed.

**During calls** both paths pause. `isCallActive()` reads the current call states from the CarPlay target properties. While a call is active, nothing is pushed, so the phone screen in the cluster is not overwritten.

**Stale data.** If there is no title for more than 120 s (`STALE_TIMEOUT_MS`), for example after unplugging, all cached values are cleared, the cover is set to "no cover" and the cluster is refreshed with empty lines.

## Writing to the cluster (MQB stack)

**CurrentStationInfo** builds the `CurrentStationInfo_Status` entity. The stock code has a branch `setStationInfoForMirrorLink` for smartphone integration. For connection type 2 (CarPlay) the stock code writes the fixed name "Apple CarPlay". The shadow writes instead:

| BAP field | Content | Type |
|---|---|---|
| `primaryInformation` | title | `pi_Type` 70 if there is a progress line, else 72 |
| `secondaryInformation` | artist | `si_Type` 73 |
| `tertiaryInformation` | album | `ti_Type` 74 |
| `quaternaryInformation` | progress line | `qi_Type` 1 |

Empty values get type 0, so the cluster hides the line. If the bridge cache is still empty, the shadow falls back to the stock media service track info. Placeholder texts that some firmware versions put there at startup are filtered out.

**ActiveSource.** The cluster only shows media details and covers for media sources, not for "smartphone". When the audio component is CarPlay (component 6), the shadow reports the first USB entry of the source list (source type 19). It also calls `CoverArt.mst2AudioChanged(true/false)` whenever CarPlay audio starts or stops, so the cover is pushed again or cleared.

**SourceState.** If the audio component is CarPlay and the bridge says shuffle is on, `stateInfo` becomes 2 (shuffle), which lights the icon.

**Refresh.** The BAP functions only send when something calls `process()`. The bridge calls `CurrentStationInfo.INSTANCE.process(-1)` (via reflection, so the bridge has no compile-time link to the shadow):

- right away when title, artist or album change
- from the ticker `cpvc-w14`, which checks every 250 ms and pushes whenever the progress line text changed, at least once per second

## The progress line

The cluster has a fourth text line that the stock firmware uses for overflow of long titles. The patch puts a small scrubber there:

```text
1:36 .........|........ -1:19
```

How it is built (`formatScrubber`):

- the line has a budget of 30 characters
- times are `m:ss`; if the track is an hour or longer, both sides switch to `h:mm:ss` (hours capped at 99)
- the bar width is `30 - 2 * (length of the duration text + 1) - 2`, clamped to 6..30 characters. For a 2:55 track that is 18 characters, for a 1:43:25 track 12
- the marker `|` sits at `elapsed * range / duration`. For tracks shorter than 3 minutes the bar keeps one free dot at each end (range = width - 3, offset 1), so start and end are visible
- right side is the remaining time with a minus

Examples:

```text
1:36 .........|........ -1:19         2:55 track
1:02:15 ......|..... -0:41:10         1:43:25 track
```

Smooth time: PPS updates the elapsed time only now and then. Between updates the bridge predicts `elapsed + time since last update + 500 ms`. A new PPS value that is within 700 ms of the prediction is treated as noise and the prediction stays, so the seconds don't jump back and forth. A bigger difference (seek, pause) is taken as is. If PPS was silent for more than 5 s, the prediction stops and the last real value is shown.
