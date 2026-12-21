# Chimera assembly

The build has two halves: the **tool** (one per filament: gears, hotend, cover) and the **toolhead** (one per printer: coupling plate, motor, switch, part cooling). New parts in each step are orange. Coupling magnets are red or blue by [polarity](#magnet-polarity).

"Front" is the side with the tool cover. Left and right are as seen from the front.

## 1. Choose your cooling

The part cooling decides which coupling plate and tool cover you print. Every tool on the printer must match the toolhead's spacing.

| | 4010 fans | 3010 fans | CPAP |
|---|---|---|---|
| | <img src="../images/assembly/preview-4010.png" width="280"> | <img src="../images/assembly/preview-3010.png" width="280"> | <img src="../images/assembly/preview-cpap.png" width="280"> |
| Coupling plate | 4010 | 3010 | 3010 |
| Tool cover | 4010 | 3010 | 3010 |
| 2510 fan spacer | Yes, one per tool | No | No |
| Air delivery | 4010 fan ducts | 3010 fan ducts | CPAP duct |
| Upper duct screws | 2x M3x40 | 2x M3x35 | 2x M3x8 |
| Tool cover screws | 4x M3x20 | 4x M3x16 | 4x M3x16 |

The plates look alike. On the 4010 plate the two side ears sit 10 mm higher.

<img src="../images/assembly/head-1b-plate-compare.png" width="600">

Then pick the plate and motor mount for your carriage: **XOL** or **SB** (Stealthburner lightweight or Chariot). The pictures show XOL. The SB parts are untested.

## 2. Hardware

SHCS = socket head cap screw.

### Per tool

| Qty | Part | Used for |
|---|---|---|
| 1 | HGX V2 gear set: reduction gear, 2 filament gears, 2 shafts, 6 bearings (3x6x2.5 mm) | Extruder |
| 1 | Bambu X1 style hotend | |
| 1 | 2510 fan | Heatbreak cooling |
| 1 | ECAS bowden collet | Filament inlet |
| 7 | M3 heat-set insert | Tool Mid, 4 front and 3 rear |
| 3 | 4x6 mm pin, one rounded end | Coupling |
| 7 | 6x3 mm round magnet | 6 for coupling, 1 for the dock |
| 3 | M3x8 SHCS | Tool Rear |
| 2 | M3x16 SHCS | Hotend |
| 2 | M3 square nut, 5.5 mm wide | Hotend |
| 3 | M3x10 countersunk | Docking |
| 4 | M3x16 SHCS (3010, CPAP) or M3x20 SHCS (4010) | Tool cover |

### Per toolhead

| Qty | Part | Used for |
|---|---|---|
| 1 | NEMA14 motor, 5 mm shaft | |
| 1 | 17 tooth BMG style motor gear, 5 mm bore | |
| 1 | Microswitch with metal lever | Tool detection |
| 2 | M2x10 self-tapping screw | Switch |
| 6 | 2x6 mm pin | Coupling |
| 6 | 6x3 mm round magnet | Coupling |
| 2 | M3 heat-set insert | Part cooling |
| 2 | M3 heat-set insert (XOL only) | Carriage |
| 2 | M3x20 SHCS | Motor |
| 2 | 21 mm M3 female standoff, or M3 nut without a toolboard | Motor |
| 2 | 3010 or 4010 blower (none for CPAP) | Part cooling |
| 2 | Upper duct screw, see the table in section 1 | Part cooling |
| 4 | M3x16 SHCS (XOL only) | Carriage, upper and lower pairs |
| 2 | M3x10 SHCS (XOL only) | Carriage, middle pair |
| 4 | M3x14 SHCS (SB only) | Carriage, upper and lower pairs |

Optional toolboard (EBB36), either mount:

| Qty: PG7 mount | Qty: plain mount | Part | Used for |
|---|---|---|---|
| 2 | 2 | M3x6 SHCS | Mount to standoffs |
| 4 | 2 | M3 heat-set insert | Board, and the PG7 clamp |
| 4 | 2 | M3x8 SHCS | Board, and the PG7 clamp |
| 2 | 2 | 3 mm spacer, printed | Board |
| 1 | 0 | PG7 cable gland | Umbilical |
| 0 | 1 or more | Zip tie | Cables |

## 3. Before you start

- Print the parts listed in [Printable Files](../Printable%20Files/README.md) and test-fit pins and magnets.
- Mark each magnet's outer face before gluing or pressing it in. They are hard to remove.

### Magnet polarity

<img src="../images/assembly/magnet-polarity.png" width="700">

The six coupling magnets form two groups:

| Magnets | Coupling plate | Tool |
|---|---|---|
| Top, bottom, left and right | N out | S out |
| The two in the middle of the vertical line | S out | N out |

The reversed middle pair helps pull the tool into alignment. You can swap N and S throughout, as long as the plate and **every** tool follow the same scheme.

Fit the plate magnets first, then use the plate to check each tool magnet: it must attract the magnet it faces.

## 4. Build the tool

Repeat for each tool.

### Tool step 1: inserts

<img src="../images/assembly/tool-1-inserts.png" width="600">

Melt 7 inserts into **Tool Mid**: 4 in the front face and 3 in the rear. Set them flush or slightly below.

### Tool step 2: pins and magnets

<img src="../images/assembly/tool-2-pins-magnets.png" width="700">

1. Clean the three pin holes in Tool Mid with a 4 mm drill bit or pin.
2. Press in the 3 pins with the **rounded end facing out**, until they bottom. About 2 mm should stand proud. A 4 mm pin and a bushing make a good insertion tool.
3. Fit 2 magnets in Tool Mid and 4 in Tool Rear. Follow the [polarity diagram](#magnet-polarity) and check each one against the coupling plate first. No magnet may stand proud of the surface.

### Tool step 3: gears

<img src="../images/assembly/tool-3-gears.png" width="700">

1. Put two bearings in each filament gear and one on each end of the reduction gear.
2. Place both filament gears in Tool Mid and slide their shafts in. The filament grooves must line up with the filament path.
3. Fit the reduction gear so its small gear meshes with the filament gear beside it. The large gear faces the rear.
4. Close with Tool Rear and 3x M3x8. Tighten evenly.
5. Turn the large gear by hand. Both filament gears must turn freely. There is no tension adjustment, so fix any binding now.

The shafts may stand slightly proud at the front of Tool Mid. The cover has room for them.

### Tool step 4: hotend and collet

<img src="../images/assembly/tool-4-hotend.png" width="500">

1. Push the bowden collet into the top of Tool Mid.
2. Slide 2 M3 square nuts up into the slots beside the hotend pocket.
3. Slide the hotend up from below until its two cross-holes line up.
4. Fit 2x M3x16 from the left, through the hotend and into the nuts. Snug is enough: the heatsink is soft.
5. Feed a piece of filament through from the top. It must reach the hotend without catching.

### Tool step 5: prepare the cover

| Inside | Outside |
|---|---|
| <img src="../images/assembly/tool-5-cover-prep.png" width="380"> | <img src="../images/assembly/tool-5b-dock-screws.png" width="380"> |

1. Fit 1 magnet in the hex pocket inside the cover. It must attract the magnet in your dock.
2. Thread the 3 docking screws into the front, directly into the plastic. **Do not tighten them down.** Leave about 2.9 mm between the cover face and the underside of each head. The dock slides into this gap; its lip is 2.2 mm thick.
3. Try the cover in a dock and adjust the screws until it slides without wobbling.

### Tool step 6: fan and cover

**3010 or CPAP spacing**

<img src="../images/assembly/tool-6a-cover-3010.png" width="700">

1. Seat the 2510 fan on the two pegs inside the cover, blowing toward the hotend.
2. Route the fan and hotend wires through the space inside the cover.
3. Keep the wires clear of the tab on the lower side of the cover. It directs airflow over the hotend.
4. Close the cover with 4x M3x16. Check that no wire is pinched and that the fan spins.

**4010 spacing**

<img src="../images/assembly/tool-6b-cover-4010.png" width="700">

As above, but put the **2510 fan spacer** between the fan and Tool Mid, and use 4x M3x20.

## 5. Build the toolhead

### Toolhead step 1: coupling plate

<img src="../images/assembly/head-1-plate.png" width="550">

1. Melt 2 inserts into the side ears from the front. For XOL, add 2 more in the holes above them.
2. Lay the 6 pins in their slots, in three pairs. They must sit fully down and must not move. A tool's rounded pins rest between each pair, so this sets the repeatability of every tool change.
3. Fit the 6 magnets flush, following the [polarity diagram](#magnet-polarity).

### Toolhead step 2: tool switch

<img src="../images/assembly/head-2-switch.png" width="550">

Solder wires to the switch first. Place it in the motor spacer with the lever facing forward, then fix it with 2x M2x10 from the side. The lever must move freely through the window in the coupling plate.

### Toolhead step 3: motor

<img src="../images/assembly/head-3-motor.png" width="700">

1. Slide the gear onto the motor shaft with its front face almost flush with the shaft tip (about 0.3 mm back). Tighten the grub screw on the flat, if the shaft has one.
2. Stack the coupling plate, motor spacer and motor. The gear passes through the bore.
3. Fit 2x M3x20 from the front, through the motor ears, into the 21 mm standoffs. Use M3 nuts if you are not fitting a toolboard.
4. The front of the gear should stand about 7.2 mm ahead of the plate.

### Toolhead step 4: mount to the carriage

<img src="../images/assembly/head-4-carriage.png" width="600">

| Position | XOL | SB |
|---|---|---|
| Upper pair | 2x M3x16 from behind, through the carriage and motor spacer, into the plate inserts | 2x M3x14 from the front, heads recessed in the plate |
| Middle pair | 2x M3x10 from the front, through plate and spacer | Not used |
| Lower pair, fitted with the ducts in step 5 | 2x M3x16, through duct, plate and **carriage spacer** | 2x M3x14, through duct and plate |

The front screws reach 4 to 5 mm into the carriage. The stack is 6.0 mm (XOL middle), 11.8 mm (XOL lower) and 8.8 mm (SB), so choose another length if your carriage needs more or less thread. Check that no screw bottoms out or reaches the rail or belts.

For XOL, place the carriage spacer behind the bottom of the plate. For SB, leave it out.

### Toolhead step 5: part cooling

Follow one option. In each, the two lower screws pass through the duct and plate into the carriage.

**3010 fans:** slide each blower into its duct with the outlet down. Fix with 2x M3x35 above and the 2 lower carriage screws.

<img src="../images/assembly/head-5a-3010.png" width="700">

**4010 fans:** same order, with 2x M3x40 above.

<img src="../images/assembly/head-5b-4010.png" width="700">

**CPAP:** fix the one-piece duct with 2x M3x8 in the ears and the 2 lower carriage screws. Then connect the tubing to the top.

<img src="../images/assembly/head-5c-cpap.png" width="650">

### Toolhead step 6: toolboard (optional)

Both mounts carry an EBB36 and fit the same standoffs. They differ in how they hold the cables.

| PG7 gland | Plain, zip tie |
|---|---|
| <img src="../images/assembly/head-6a-toolboard-pg7.png" width="450"> | <img src="../images/assembly/head-6b-toolboard-plain.png" width="450"> |
| Clamps an umbilical in a PG7 cable gland | No special routing, cables are zip tied to the mount |

1. Melt 2 inserts into the board holes. For the PG7 mount, add 2 more for the clamp.
2. Screw the mount to the 21 mm standoffs with 2x M3x6.
3. Fit the board with 2x M3x8, with a 3 mm spacer under each side.
4. **PG7:** close the clamp around the gland with 2x M3x8. **Plain:** zip tie the cables to the mount.

Leave enough slack for the full travel, and check the [Y endstop note](../README.md#electronics) for clearance.

## 6. Check before printing

- [ ] A tool snaps onto the plate and sits on all three pin pairs without rocking.
- [ ] The switch changes state when a tool is seated and when it is removed.
- [ ] The motor gear meshes with the tool's large gear without lifting the tool. If it lifts, move the motor gear or check the pins.
- [ ] The motor drives filament in the right direction.
- [ ] Every tool sits the same way and attracts at every magnet.
- [ ] Every tool slides in and out of its dock by hand.
- [ ] Ducts and nozzle clear the bed, docks and frame over the full travel.
