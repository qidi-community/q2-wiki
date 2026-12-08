# QIDI Box: filament jams

## Quick troubleshooting

| What you see | Likely cause | Go to |
|-|-|-|
| Slot runs out, Box logs it empty, but the printer keeps "printing" with nothing coming out | Kinked end of the spool stuck in the filament path | [1](#1-kinked-end-of-the-spool) |
| Box feeder grinds or can't push filament | Jam in the Box feeder | [2](#2-jam-in-the-box-feeder) |
| Loading/unloading is stiff, or jams keep coming back in the same slot | Worn PTFE tube or loose coupler | [3](#3-worn-ptfe-tubes-or-loose-couplers) |
| Box feeding motor stalls or is noisy, spool doesn't turn smoothly | Debris on the support shaft, or a spool the Box doesn't handle well | [4](#4-spool-and-support-shaft-problems) |

Also check you're not running a material the Box doesn't handle ([5](#5-materials-to-avoid-in-the-box)).

## 1. Kinked end of the spool

When a spool in the QIDI Box runs out, the kinked last bit of filament can cause a clog/jam. One possible place it gets snagged is the quick connectors on the back of the Box, which have very narrow openings.

**Symptom:** the Box logs the slot as empty, but the leftover filament can stay in the PTFE tubes all the way from inside the Box, through the 4-way splitter, and into the extruder head. The extruder filament sensor still sees filament, so the Q2 keeps trying to print with nothing feeding, and [automatic switching to the next spool](https://wiki.qidi3d.com/en/QIDIBOX/box-auto-refilling) doesn't happen.

**Fix:** pull the stuck piece out. If it's stuck inside the Box, see [2](#2-jam-in-the-box-feeder).

**Prevention:** two options below.

### AMS saver / snag cutter

A tension-triggered cutter at each spool cuts the filament when it pulls tight at the end of the spool, so kinked ends are cut before entering the box. The cutter is designed for Bambu's AMS, so it needs a base to mount on the QIDI Box.

Some suggested starting points (please update if this can be simplified):

- Cutter: [AMS 1 Saver Snag Cutter V5.0](https://makerworld.com/en/models/957400) by Hexavalent (assembly instructions and video are on that page). Uses Bambu X1/P1/A1 blades.
- QIDI Box base for the V5 cutter: [Printables 1682995](https://www.printables.com/model/1682995-base-for-ams-1-saver-snag-cutter-v50) by Gleb Grigorian
- QIDI Box base for the AMS 2 Pro saver: [Printables 1483937](https://www.printables.com/model/1483937-qidi-box-base-plate-for-using-ams-2-pro-saver-snag) by RVfan
- Removing the metal ring from the Box's feed port so it takes a 4 mm PTFE tube: [MakerWorld 1899113](https://makerworld.com/models/1899113)

### Bypass the rear quick connectors

Reddit user TriestGieter [opened up the Box](https://www.reddit.com/r/QidiTech3D/comments/1yfuht4/fixing_jams_on_empty_spools_with_the_qidi_box/) and suspected jams occur at the thin quick connectors on the back. Each slot has a short PTFE tube from its extruder to its quick connector, and a second tube from there to the 4-way splitter. TriestGieter's workaround was to remove the quick connector and have one single PTFE tube go all the way from each extruder to the 4-way splitter.

<img src="./images/rear-quick-connector.jpeg" width="300" alt="Rear quick connector with its narrow opening">

*The rear quick connector. Photo: TriestGieter*

Their fix: remove the quick connectors and run one longer PTFE tube per slot from the feeder straight out to the 4-way splitter, so there's no narrow spot for a bent end to snag on.

<img src="./images/quick-connector-bypass.webp" width="500" alt="Back of the QIDI Box with PTFE tubes run straight to the splitter">

*Back of the Box after the bypass. Photo: [TriestGieter](https://www.reddit.com/r/QidiTech3D/comments/1yfuht4/comment/19ttigqx6ygg4/)*

- You have to take the Box apart (see the cover removal video in [2](#2-jam-in-the-box-feeder)). Keep the screws sorted.
- Removing the connectors leaves 4 holes in the back of the Box. TODO: printed PTFE pass through model?

## 2. Jam in the Box feeder

Official Qidi videos for getting at the Box's feeder:

1. [Remove the Box cover](https://drive.google.com/file/d/1V7n8nJnuHJA9LpIeaR-2abiKY4jVTX9u/view)
2. [Access the feeder extruder and check for a clog](https://drive.google.com/file/d/16ZDm6gHV14zWUksG6gHoY7NMtSfM2oFk/view)
3. [Reassemble the Box cover](https://drive.google.com/file/d/1dy7H5iL5x9sO7pecyERi5ie-D9qh-7bK/view)

## 3. Worn PTFE tubes or loose couplers

From [QIDI BOX Maintenance](https://wiki.qidi3d.com/en/QIDIBOX/maintenance):

- PTFE tubes are consumables. Scratches, kinks or debris inside add friction and cause feeding failures. Replace them if loading/unloading is stiff, especially after abrasive filaments (carbon fiber, glow-in-the-dark).
- When fitting a tube, cut the end cleanly, push it all the way into the coupler, and avoid sharp bends.
- Gently pull on the tube at each coupler. If it slips, or the coupler is cracked, replace the coupler.

## 4. Spool and support shaft problems

From [Notes for QIDI BOX](https://wiki.qidi3d.com/en/QIDIBOX/notes-QIDIBOX) and [QIDI BOX Maintenance](https://wiki.qidi3d.com/en/QIDIBOX/maintenance):

- The Box takes spools 50-72 mm wide and 195-202 mm in diameter. Some 195 mm spools are out of round or warped; use a spool adapter for those.
- Cardboard spools aren't supported. They wear the active support shaft and can stop the spool turning. Use a spool adapter ring if you want to use them anyway.
- Dust or debris on the support shaft can make the feeding motor stall. Clean it with a soft brush or compressed air.

## 5. Materials to avoid in the Box

From [Notes for QIDI BOX](https://wiki.qidi3d.com/en/QIDIBOX/notes-QIDIBOX):

- Flexible or absorbent filament (TPU, TPE, PVA) can get stuck in the feed tubes or hub.
- Hard or brittle filament (CF/GF-filled, some silk PLA, glow-in-the-dark PLA) wears the PTFE tubes and can snap.