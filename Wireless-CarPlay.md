CarPlay without a cable and without a dongle. The head unit itself takes the wireless session, with its own Bluetooth and Wi-Fi. This is **not in v2.0 and not released**. It runs as a test build in my car (ZR, H29.344.66).

## How it works

1. The iPhone connects over Bluetooth. The CarPlay handshake (iAP2) runs over that link, with the auth chip that is already in the unit.
2. The iPhone gets the Wi-Fi data of the head unit and joins its hotspot.
3. A receiver on the head unit takes the wireless session and passes it on to the stock CarPlay service, so picture, sound and touch go the same way as with a cable.
4. The song data goes to the cluster through the same bridge as with a cable.

## What runs in my car

One package for cable and wireless, based on my own version of the patch.

| Part | State over Wi-Fi |
|---|---|
| Picture, sound, touch | works |
| Title, cover, shuffle in the cluster | works |
| CarPlay map in the cluster | works (part of the paid release) |
| Telephony in the cluster | recents list, incoming and outgoing calls work, with sound and microphone. |
| Turn by turn in the cluster | works |
| Ambient light from the cover | works |
| Dolby Atmos | works |
| Two iPhones, switching between them | works |
| Own device menu | works, see below |

Also in the same package, the same as with a cable: display scale, PDC view, brightness, phone name and volume number. More about them: [What Comes Next](https://github.com/xPaiiN/mst2-carplay-vc/wiki/What-Comes-Next). 

Tested with an iPhone 14 Pro and an iPhone 15 Pro.

## Own device menu

The patch brings its own device menu, inside the Full Link settings of the HU. It can replace the stock device manager completely:

- list of all phones with their state: wireless, USB, Bluetooth only
- connect, disconnect and remove a phone, choose the main phone
- switch between wireless and cable
- start automatically with the car
- all settings of the patch in one place: cluster, map, video, audio, ambient light
- collect logs and restart the receiver without a console

The current version with a cleaner layout, own icons and connection steps like "2/4 WLAN" has been running in my car successfully for a few months.

## What is still open

- basically not much, everything works stable so far.
- other head units and HMI versions: nothing tested

## State and ETA

It is close to daily use in my car: once connected it runs stable, with sound, map and cover. The work left is mostly bugfixes, stability and getting it to work with very long sessions

There is no release date yet/ever. 

## What it has to touch

The CarPlay service, the Bluetooth adapter and the firewall of the unit, `cpu.conf` and `iap2.cfg`. In total, 20 files will be replaced on the HU. That is a lot more than v2.0, which only adds a jar and a small helper.
