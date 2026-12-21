# chimera-toolchanger

<img src="images/Toolhead.jpeg" alt="Chimera" width="200">

A tool changing system for Klipper based printers.

<img src="images/6tools.jpeg" alt="Chimera" width="600">

### Current State
pre-Alpha/Alpha
Changing and calibration work, supporting infrastructure is needed for reliable printer i.e. nozzle guards on the docks and tool sensing. At this point configuration is the component holding it back.

but it does work....

[Changelog](./Changelog.md)


|     Sample Prints           |                   |
| ---------------------- | ---------------------- |
| <img src="images/sample-prints/dragon-1.jpeg" alt="dragon 1" height="200"> | <img src="images/sample-prints/dragon-2.jpeg" alt="dragon 2" height="200"> |
| <img src="images/sample-prints/panda-in-progress.jpeg" alt="in progress" height="200"> | <img src="images/sample-prints/panda.jpeg" alt="panda" height="200"> |
| <img src="images/sample-prints/multicolor-1.jpeg" alt="dragon 1" height="200"> | <img src="images/sample-prints/tpu_print.jpg" alt="tpu and pla print" height="200"> |
| <img src="images/sample-prints/pegasus.jpeg" alt="dragon 1" height="200"> | <img src="images/sample-prints/Firetruck.jpeg" alt="tpu and pla print" height="200"> |

[Timelapse (4x speed)](https://youtube.com/shorts/eu6byF03On0?feature=share)

## The Idea
I want a toolchanger that changes the filament path without changing the entire toolhead. I also want to throw this on an existing 2.4 without losing a large amount of print volume. There's a lot of great projects that are either in active development or some stage of published but I wanted something slightly different. This specific project is an attempt to take the things i like and mash them together hence the "chimera" name. This is not a condemnation of those projects and whatever components they use (I'll likely build some of those projects in the future) but rather an experimentation to see where some other ideas can lead.

I'd like to mention a few inspirations here:
* [The Medusa HC project](https://github.com/Irbis3D/MedusaHC)
* The A4T-C project (one of the voron usermods mixtape channels in their discord)
* [The Blackbox toolchanger](https://blackbox3d.xyz)
* Armored Turtle and their preview of the ["teased" armored turtle changer](https://youtu.be/wiunEjQLO7o?si=8A-k8uzNSUXgyrMH&t=1113)
* [CXChanger](https://github.com/WheelsTheCat/CxChanger) (English translation)
* Discord user ycsy in the A4T-C channel as his Maxwell coupling was remixed for this project

Also, I've remixed some components including:
* [protoxtruder 2](https://www.printables.com/model/822947-protoxtruder-20) and [susburner](https://github.com/ArmoredTurtle/SUSBurner) which were referenced for the extruder.
* [A toolboard mount with PG7 gland](https://www.printables.com/model/974927-wwg2-nh36ebb36-mount-for-pg7-gland)
* [A mounting solution for 1515 extrusion](https://www.printables.com/model/1675728-voron-24-indx-tool-top-mount-1515-extrusion) on a 2.4 (used for docks) 

Many systems are attempting this style of toolchanger using different mechanisms. I'm seeing the opening of extruder gears and the use of pins for alignment as common approaches. Some extruder opening systems leverage toolhead motion (relying on x and y motors), a servo, or even engaging the extruder gears to pry open the mechanism. These aren't bad ideas but I wanted to approach a system that's simpler. I took some time to look at the Flashforge Creator 5, the Blackbox, and even the "teased" armored turtle changer (ATC) as they all swap gearsets along with the hotend. This adds an additional cost per tool but allows a simpler changing mechanism if done correctly. There's no leverage that is needed to open the extruder and you don't have to worry about skipped steps or burning out a servo. This project uses a carriage mounted motor with a 17 tooth bondtech motor gear that meshes with a set of hgx v2 gears attached to the hotend, similar to the ATC and Blackbox projects. Additionally it uses a maxwell coupling (derived from user ycsy in the A4T-C project channel and cxchanger) to achieve repeatable coupling. My thoughts around the maxwell coupling in this scenario are that it gives the tool more wiggle room before gear engagement to get it seated correctly. 

Testing the mechanism has shown promise and I'm beefing up the system to verify reliability. Excessive flow would normally cause the extruder to skip but in this case causes the maxwell coupling to unseat. Flow seems to easily handle 18 to 20 mm3/s but I need to test to confirm if this is limited by the coupling or by the max flow of my hotends (cheap x1 clones).



<img src="images/chimera-preview.png" alt="Chimera Render" width="300">


| Toolhead               | Tool.                  |
| ---------------------- | ---------------------- |
| <img src="images/toolhead-preview.png" alt="Chimera Render" height="200"> | <img src="images/tool-preview.png" alt="Chimera Render" height="200"> |


## Toolhead

The toolhead carries the part fans and extruder motor in addition to a tool detection sensor. The motor requires a 5mm shaft for a bond tech-style 17 tooth motor gear that was part of the BMG gear sets before the smaller nema 14 motors with an integrated gear became common. The part cooling fans were designed to be modular and prioritized footprint over capability to try and keep the size of tools minimal. For this reason 3010 blower fans were originally used. The LDO fans meant for the jabberwocky project provide high static pressure and perform well here. 4010 and CPAP options are now also available. The Maxwell coupling side on the toolhead uses 6 2x6mm pins and an additional 6 6x3mm round magnets. The detection sensor uses a standard microswith (with metal lever) in the toolhead and locked in place with 2 m2x10 self tapping screw

The toolhead is designed around the xol carriage though adapting to a standard stealth burner carriage shouldn't be difficult. Testing has been conducted with the standard xol cartographer probe mount though any options that work with xol should work.

Notes:
* ~~The toolhead's motor gear can also be used with the Blackbox project's [IGUS SLS printed motor gear](https://kb-3d.com/store/motion-system/31-blackbox-igus-sls-extruder-drive-gear-1634506563098.html). This might help with longevity as it's meant to seat into a gear where the stock bondtech motor gear was not designed around that constraint. Further testing (and a grub screw) is needed~~ This gear was not gripping well and skipping steps. Still needs further testing but priority is low as the stock motor gear has been working well.

* The 3010's fan ducts have undergone basic CFD analysis to confirm air is going under the nozzle but further optimization will eventually be done. The fan ducts are modular for this purpose to avoid reprinting large parts after optimizing fans (and maybe something else...). 

* An experimental toolhead plate and spacer is uploaded as a step file that in design is compatible with the standard [lightweight stealthburner carriage](https://vitalii3d.com/products/super-lightweight-carriage-for-voron-printers-1) and the new chariot carriage. An eddy probe for these will need different spacing than a stealthburner and will include a spacer for the lightweight x carriage and the chariot carriage. This design is untested currently.

## Tools

A tool is composed of a set of hgx v2 gears in a fixed arrangement (no tensioning) with a Bambu X1 style hotend. While a set of gears and a hotend are needed for each tool these can be regularly found for $15 or less each so the cost can be minimized as long as engineering hotends aren't used. A goal here was to be able to mix and match X1 style hotends with a few nice ones and a few cheap ones if desired. A 2510 hotend fan is also used per tool to cool the heatbreak. The maxwell portion of the tool uses 3 4x6mm rounded pins (6mm total length with an approximately 2mm fillet on one end) to interface with the pins on the toolhead carriage. A set of 6 3x6mm magnets attracts it to the toolhead.

The front of each tool has a cover that contains the screws used for docking and a hollow space to manage wires.

Notes:
* The gears are fixed as there's no room for a tensioning mechanism. I'm playing with different gear spacings to maybe have specialized tools for flexibles. 

## Docks
As I'm prototyping on a 2.4 the current dock is designed to use z motion to lift the tool up and lower it into the cradle then move backwards in y to disengage. I'm also using a 1515 bar across the top of the printer as I have one available that was to be used for another tool changing system before I pivoted here. 

Notes:
* This can be easily adopted to an XY only docking system but my printers with a fixed gantry are occupied and I'm not interested in disassembling them. I will most likely create something for a trident if this project continues but I have none to prototype on so I will work from CAD only.

* The dock will eventually incorporate a switch to detect which tools are present and be able to initialize to any tool.

## BOM
Full hardware lists per tool and per toolhead are in the [assembly guide](./Assembly/README.md#2-hardware). The more unique parts are called out here.

* 4mm diameter x 6mm length rounded pins - 3 per tool
    * [amazon](https://www.amazon.com/uxcell-Stainless-Chamfered-Support-Elements/dp/B0FBRKT4RL/ref=sr_1_8?crid=1AL61681YVNDI&dib=eyJ2IjoiMSJ9.V8MEiZ9BOPZm-nchvICEDJk8DrG1bya2DHEcvOpMBwl5XLndpX9eXZ0njNhFO9nWBy3444o5V-w52AKfFjMwPVvcKf1d_3Dfh2ALsxsdCeDXH3-InDxS2KaT3yH8wUNcgwD89prV_T3-yyCSvzwgyT6Zyaprxv3TiKxdgcTrb-b7d8s9-_7wnJXpe1eLKoqJJNPzU7shNxwpaoyEa8j8AKRCd2ai5OJamPz1srhkNmc.eIAhkc0L6HNptNTIK_D2SciyyWexrbIX8f7pkO10R9g&dib_tag=se&keywords=4mm+round+pins+6mm&qid=1793592934&sprefix=4mm+round+pins+6%2Caps%2C340&sr=8-8)
    * [aliexpress](https://www.aliexpress.us/item/3256807253015720.html?spm=a2g0o.order_detail.order_detail_item.7.1749126ad62KAo&gatewayAdapt=glo2usa)
    * inserting these might be easier having a 4mm drill bit on hand or any 4mm pin to ream out the hole. I also used a 4mm pin with a bushing to hold the pin and push on it to insert.
* 2mm diameter x 6mm length pins - 6
* 6mm diameter x 3mm thick round magnets (n52 preferred) - 6 for each toolhead, 7 more per tool, 1 more per dock
* HGX V2 gears - 1 per tool
* X1 style hotend - 1 per tool
* 17 tooth motor gear (bondtech) - hardened steel has been tested but bras should be just fine
* Nema 14 motor with a 5mm shaft
* PG7 cable gland (used in optional toolboard mount)
* Various M3 bolts
* M3 countersunk 10mm bolts for docking points - 3 per tool
* 2 3010 blower fans for cooling
* standoffs for toolboard mounting - I'm using 21mm currently


## Assembly
**[Step by step assembly guide](./Assembly/README.md)**

| 4010 fans | 3010 fans | CPAP |
| --- | --- | --- |
| <img src="images/assembly/preview-4010.png" alt="Chimera 4010" width="280"> | <img src="images/assembly/preview-3010.png" alt="Chimera 3010" width="280"> | <img src="images/assembly/preview-cpap.png" alt="Chimera cpap" width="280"> |

The top, bottom and side coupling magnets share one polarity and the two in the middle of the vertical line are reversed, which helps align the tool. See the [magnet diagram](./Assembly/README.md#magnet-polarity). 

Also inserting the round head pin can be tedious but is made easier with a 4mm drill bit or a 4mm pin to ream out the hole. Additionally I've been using a 4mm pin and bushing to make an insertion tool to hold and push on the rounded pin.

## Electronics
TBD

Please note: If there's a Y endstop mounted on the motor, the included toolboard mount may interfere with the raised bumper on the gantry to actuate the switch. I fixed this initially by cutting the actuator in half and mounting it only on the outside screw. A new bumper will be included in the files.

I'm using a jst 6 pin connector and extension for wiring at the toolhead.

<img src="images/wiring-tool.jpeg" alt="wiring in the tool" height="200">

I have designed a mounting solution for a Hydra board on the rear of a Voron machine [here](https://github.com/rilmar/Pyle)


## Other Notes
A 'chimera blank' CAD file was uploaded that contains no geometry from the xol or stealthburner style mounts. This is to facilitate a custom carriage or easier adaption to another carriage should anyone wish to pursue the modification.

## Software
TODO

I'm currently using klipper-toolchanger and ignoring the extrusion motor section of each extruder. The toolhead mounted extruder is defined as a shared extruder and synced to the relevant extruder's motion queue on tool change.

## License

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
