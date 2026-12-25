The cluster doesn't know what CarPlay is. The head unit only tells it which **source** is playing, as one number, the source type. The cluster picks the layout from that number: the icon, the text lines and whether there is room for a cover. This is why the album cover in the middle was missing for so long, and it took about 50 test builds to get it there.

## The bug: no cover in the middle

The Virtual Cockpit has more than one place for a cover: small ones in the outer dials and the big one in the middle. With CarPlay the small one could be filled early on, but the middle stayed empty. The same iPhone played as a normal USB device showed the cover everywhere. So the picture was fine and the cluster can draw it, it just didn't want to for CarPlay.

## Where the number is sent

- BAP function 16 (`ActiveSource`) carries `sourceType` as one byte, together with a list reference and a number (the 2 in "SD 2")
- BAP function 22 (`CurrentStation_Handle`) says which entry of the source is playing
- the kombi picture server sends the cover together with the same source type and handle

There is no second byte for the icon. Whoever changes the source type changes icon and layout together.

## All source types

From the stock class `ActiveSource_Status`:

| Type | Source | Type | Source |
|---|---|---|---|
| 0 | no source | 21 | Bluetooth stream |
| 1, 2, 3 | FM, AM, DAB | 22 | Bluetooth remote control |
| 4, 5 | Sirius/XM | 23, 24 | DVB video, DVB audio |
| 6, 7 | CD, CD changer | 25, 26 | short wave, long wave |
| 8 | DVD | 27, 28 | WLAN storage, WLAN player |
| 9 | TV | 29, 30 | Blu-ray, Blu-ray changer |
| 10 | HDD | 31 | flash memory |
| 11 | SD | 32, 33 | AUX video TV, HDMI |
| 12 | TP memo | 34, 35 | online storage, online radio |
| 13, 14 | AUX audio, AUX video | 36 | common list |
| 15 | portable device (MDI/AMI) | **37** | **Apple CarPlay** |
| 16 | generic player | 38 | MirrorLink |
| 17 | AM traffic info (Japan) | 39 | Android Auto |
| 18 | DVD changer | 40 | Baidu CarLife |
| **19** | **USB** | 255 | unknown |

## What the cluster does with them

| Type | Small cover | Cover in the middle | Notes |
|---|---|---|---|
| 11 SD | yes | yes | works, but shows an SD icon |
| 18 DVD changer | yes | yes | works, but shows a DVD icon |
| 19 USB | yes | yes | **used by the patch** |
| 22 Bluetooth | yes | no | |
| 37 CarPlay | no | no | grey CarPlay logo and three text lines |

So the type that is made for CarPlay is the one without a cover. There are two locks:

1. **Head unit:** the stock class `CoverArt` only sends covers for the types 6, 7, 8, 10, 11, 15, 16, 18, 19, 20, 21 and 22. For 37 it even tells the cluster to clear the picture. This one could be patched.
2. **Cluster:** which layout has a cover in the middle is decided in the firmware of the cluster. That is a different control unit, the patch can't change it. The table above comes from tests in my car, not from the cluster code.

## Why 19 alone wasn't enough

The stock HMI already points CarPlay at the first USB entry (19) if there is one. The middle stayed empty anyway, because the other parts didn't match a real USB source: for CarPlay the stock HMI sends an invalid handle, and "Apple CarPlay" as text. The cluster needs all of it at the same time:

| Part | Stock with CarPlay | With the patch |
|---|---|---|
| source type | 19 if a USB entry exists, otherwise 0 | always 19 |
| number | 0 | 0, so it says "USB" and not "USB 1" |
| handle | invalid | a fixed valid one (1) |
| text lines | "Apple CarPlay" | title, artist, album, progress line |
| cover | none | the JPEG from [Cover Art](https://github.com/xPaiiN/mst2-carplay-vc/wiki/Cover-Art), sent with type 19 and the same handle |

This only happens while CarPlay audio is playing (audio component 6). Radio, SD and a real USB stick keep their stock values. When you switch to the radio, the picture is cleared.

## How we got there

1. sending the cover with type 22 filled only the small one
2. reporting CarPlay as SD, DVD or USB changed the layout in the middle, but still without a cover
3. a test picture in the running USB source was the first cover in the middle, so the way was right
4. type, handle and live cover together gave the first real CarPlay cover in the middle
5. SD, DVD and USB were compared, USB was the cleanest one

## The price

The cluster shows a USB icon instead of the CarPlay logo. Logo **and** cover would need a change in the cluster firmware, because the icon comes with the source type.
