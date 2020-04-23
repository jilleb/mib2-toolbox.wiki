# Carskin for Mystery Blue Seat Leon ST Cupra MY2019
⚠️ **This guide is based on the firmware `1409`. For other firmwares you need to rename the filenames to your specific ones.** ⚠️ 

ℹ️  _Currently filenames are also available for firmwares: `1219` , `1447`_

🔍 All needed files can be found here: `/Modifications/Graphics/Seat/Carskins/ST/Mystery Blue/...` or [click](https://github.com/jilleb/mib2-toolbox/tree/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue)

***
## Overview
I´ve created a skin for my own car and if your car surprisingly matches my spec you can use this skin too or use my images to modify it to your car. I´ve changed every image of the car to my spec, i.e. added the panorama roof. I also changed the interieur images from manual to DSG and added the virtual cockpit with content (Cupra-View).

The images works out of the box for firmware `1409` and `1447` but you can also use them in other firmwares. You only need to find the according images in your firmware and overwrite them. Some additional firmwares are listed and added to the files but they aren´t tested.

![Teaser](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_638.png)

In-car photos from skin in usage: [Gallery](https://imgur.com/a/ggRksBF)

Spec overview:
* Seat Leon ST Cupra (modelyear 2019)
* Copper Seat-Logo (outside and inside)
* "Virtual Cockpit" insturment cluster 
* Panorama roof
* Full PDC and RVC (there are some images missing if you only have front or back PDC without RVC)
* Retrofitted TPMS 

## How To
### Manual mode
1. Use the Toolbox Greenmenu option to dump your skins to SD
2. Extract the `skin0` with the script `extract-mcf` found in `/Tools/`
3. Overwrite the extracted images in `skin0` with the new images (double check before overwriting if images looks similar!)
4. Compress your skin with the script `compress-mcf` found in `/Tools/`
5. Use the Toolbox Greenmenu option to replace your `skin0` on the unit
6. Restart the unit
7. Done 

### Skin-File
You can use this already compressed skinfile to overwrite your skin if you havent done any changes yourself to skin0 before. Bare in mind this will only work with firmware `1409` and `1447`!

Download: [images.mcf](https://drive.google.com/open?id=1qBsPOKZs6u9u1FqB5QCySu9xJr-A6w90)

1. Download the `images.mcf` file
2. Copy it to your Toolbox equipped SD in the folder `/Skinfiles/skin0/`
3. Open the Greenmenu
4. Go to customization and choose skin
5. Overwrite the `skin0`
6. Reboot the unit

## Images & Usage
| Image | FW 1447 & 1409 | FW 1219* | Additional Info |
| --- | --- | --- | --- |
| ![Backview small](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_232.png) | img_232.png | img_153.png | Can´t find this image activly used in the system. Maybe used in smaller screens than 8". |
| ![Topview small](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_391.png) | img_391.png | img_277.png | Used as PDC overlay when using RVC - [Demo](https://i.imgur.com/b2jphO5.jpg) |
| ![Sideview](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_415.png) | img_415.png | img_298.png | Used in cosumption overview - [Demo](https://i.imgur.com/puwLmfd.jpg) |
| ![Backview 1](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_464.png) | img_464.png | img_343.png | Used in ECO Trainer - [Demo](https://i.imgur.com/nGjIuST.jpg) |
| ![Backview 1 grayed](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_465.png) | img_465.png | img_344.png | Used in ECO Trainer when engine is off |
| ![TPMS Backview greyed 1](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_550.png) | img_550.png | img_422.png | Used in carstatus TPMS overview when low pressure detected on all tires |
| ![TPMS Backview greyed 2](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_551.png) | img_551.png | img_423.png | Used in carstatus TPMS overview when engine is off |
| ![TPMS Backview](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_552.png) | img_552.png | img_424.png | Used in carstatus TPMS overview when engine running and everithing is finde - [Demo](https://i.imgur.com/JcsCRXG.jpg) |
| ![Topview](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_605.png) | img_605.png | img_476.png | Used for ParkPilot - [Demo](https://i.imgur.com/DdfSIL7.jpg) |
| ![Full car greyed](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_637.png) | img_637.png | img_502.png | Used in carstatus when engine is off |
| ![Full car](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_638.png) | img_638.png | img_503.png | Used in carstatus when engine is on - [Demo](https://i.imgur.com/7T8Swq7.jpg) |
| ![Inside 1](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_715.png) | img_715.png | img_574.png | Used in the comfort consumption overview - [Demo](https://i.imgur.com/PW2KF1b.jpg) |
| ![Inside 2](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_748.png) | img_748.png | img_605.png | Used in the aircon overview - [Demo](https://i.imgur.com/xK4IYE8.jpg) |
| ![Inside 3](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_842.png) | img_842.png | img_682.png | Used in the aircon submenu "AirCare Clima" - [Demo](https://i.imgur.com/BKX2DS8.jpg) |
| ![Inside 4](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Seat/Carskins/ST/Mystery%20Blue/1409/img_949.png) | img_949.png | img_769.png | Used in the settingsmenu for ambientcolor and lighting - [Demo](https://i.imgur.com/H24dflW.jpg) |

\* Not tested in the car in lack of downgrading possibilities. Some images are double in the firmwares so the is a chance that in older firmwares it didn´t use the first one so you have to try it yourself.

## Changes in detail
* Colorchange to Mystery Blue
* Colorchange to copper Seat logo (front, back & steering wheel)
* Black Cupra flag in the grill
* Adding panorama roof
* Black roof rails
* Black CUPRA lettering on the trunk
* Removal of Cupra flag on the trunk
* Virtual Cockpit (digital cluster) instead of analog cluster 
* Instead of a black screen as digital cluster adding the modelyear 2019+ Cupra view into the cluster
* Removal of Cupra flag in the bottom of the steering wheel
* DSG switchgear instead of manual switchgear
* Removal of clutch pedal
* Adding the bigger brake pedal 
* Removal of some chrome surroundings matching the real spec (door leavers, steering wheel, aircon,...)