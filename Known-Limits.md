**Song info stays empty after boot.** Rarely the iAP2 link stalls right at the start. Most likely the stock driver stamps a packet with an ACK number that is older than the one it already sent. The iPhone then answers with a link reset every 2 seconds, and the driver ignores the reset and repeats `StartNowPlayingUpdates` forever. CarPlay itself keeps running, it uses its own connection. Unplugging USB and reconnecting after 5 seconds cleared it in the field test. A fix would need a small library inside `mm-ipod` to keep the ACK numbers in order. v2.0 has no fix for this. Please open an issue if you see it on your unit.

- PQ is checked against dumps only
- H29.319 is checked against dumps of real units and a user report, not in my car; H29.319.120 is checked against two firmware packages (ZR and PQ, EU)
- NA and CN on H29.344.66, H29.319.120 and H29.319.76 are allowed because the jar has no region logic, not because a unit was tested
- H28 (03xx), H25 (02xx), H24 and RoW are not supported yet, install stops on them
- the cover depends on the iAP2 trace; if the phone or app sends no artwork, there is no cover
- the cover can take a few seconds after a track change (stable size for 2 s, helper scan every 2 s)
- Share to External Maps sometimes shows a timeout on the iPhone even though the destination arrived
- only one patch can own the media BAP classes; AAtoKombi and this patch exclude each other for now
