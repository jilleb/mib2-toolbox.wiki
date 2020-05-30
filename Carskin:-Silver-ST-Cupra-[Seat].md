# Carskin for Silver Seat Leon ST Cupra MY2019
⚠️ **This guide is based on the firmware `1409`. For other firmwares you need to rename the filenames to your specific ones.** ⚠️ 

ℹ️  _Currently filenames are also available for firmwares: `1219`, `1338`, `1447`_

🔍 All needed files can be found here: `/Modifications/Graphics/Car-Skins/Seat/ST/Silver/` or [click](https://github.com/jilleb/mib2-toolbox/tree/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver)

***
Based on my [Mystery Blue skin](https://github.com/jilleb/mib2-toolbox/wiki/Carskin:-Mystery-Blue-ST-Cupra-%5BSeat%5D) I also made a skin for a silver car. In fact these are the stockimages with slight modifications according to the individual specs of the car. You can read more background on the wiki for the blue skin.

You only need to find the according images in your firmware and overwrite them. Some filenames for firmwares are listed.

![Teaser](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/car.png)

### Spec overview:
* Seat Leon ST Cupra (modelyear 2020)
* Copper Seat-Logo (outside and inside)
* "Virtual Cockpit" insturment cluster 
* Panorama roof
* Full PDC and RVC (there are some images missing if you only have front or back PDC without RVC)

### Changes in detail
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
* The car had no TPMS retrofit but for completeness I've also done the screens 🤣 

## Images
| Image | Grapic |
| --- | --- |
| Car | ![Car](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/car.png)
| Car grey | ![Car grey](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/car_grey.png) |
| Ecotrainer | ![Ecotrainer](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/ecotrainer.png) |
| Ecotrainer grey | ![Ecotrainer](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/ecotrainer_grey.png) |
| TPMS | ![TPMS](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/tpms.png) |
| TPMS grey | ![TPMS grey](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/tpms_grey.png) |
| TPMS all | ![TPMS all](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/tpms_all.png) |
| PDC | ![PDC](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/pdc.png) |
| PDC small | ![PDC small](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/pdc_small.png) |
| Back small | ![Back small](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/back_small.png) |
| Tripoverview | ![Tripoverview](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/tripoverview.png) |
| AirCare | ![AirCare](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/aircare.png) |
| Interieur lighting | ![Interieur lighting](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/interieur_lighting.png) |
| Climatronic | ![Climatronic](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/climatronic.png) |
| Energy consumption | ![Energy consumption](https://raw.githubusercontent.com/jilleb/mib2-toolbox/master/Modifications/Graphics/Car-Skins/Seat/ST/Silver/energy_consumption.png) |

## How To
### Skin-File
You can use this already compressed skinfile to overwrite your skin if you havent done any changes yourself to `skin0` before. Bare in mind this will only work with firmware `1409` and `1447`!

Download: [images.mcf](https://drive.google.com/file/d/1FgfNjH2aPP4F-lK33D6t92HLtqyLQfDm)

1. Download the `images.mcf` file
2. Copy it to your Toolbox equipped SD in the folder `/Skinfiles/skin0/`
3. Open the Greenmenu
4. Go to customization and choose skin
5. Overwrite the `skin0`
6. Reboot the unit

### Manual mode
1. Use the Toolbox Greenmenu option to dump your skins to SD
2. Extract the `skin0` with the script `extract-mcf` found in `/Tools/`
3. Overwrite the extracted images in `skin0` with the new images (double check before overwriting if images looks similar!)
4. Compress your skin with the script `compress-mcf` found in `/Tools/`
5. Use the Toolbox Greenmenu option to replace your `skin0` on the unit
6. Restart the unit
7. Done 

### Filenames
| Firmware | Imagefile | Description |
| --- | --- | --- |
| 1219* | img_503.png | Car |
| 1219* | img_502.png | Car grey |
| 1219* | img_343.png | Ecotrainer |
| 1219* | img_344.png | Ecotrainer grey |
| 1219* | img_424.png | TPMS |
| 1219* | img_423.png | TPMS grey |
| 1219* | img_422.png | TPMS all |
| 1219* | img_476.png | PDC |
| 1219* | img_277.png | PDC small |
| 1219* | img_153.png | Back small |
| 1219* | img_298.png | Tripoverview |
| 1219* | img_682.png | AirCare |
| 1219* | img_769.png | Interieur lighting |
| 1219* | img_605.png | Climatronic |
| 1219* | img_574.png | Energy consumption |
| 1338* | img_546.png | Car |
| 1338* | img_545.png | Car grey |
| 1338* | img_374.png | Ecotrainer |
| 1338* | img_375.png | Ecotrainer grey |
| 1338* | img_461.png | TPMS |
| 1338* | img_460.png | TPMS grey |
| 1338* | img_459.png | TPMS all |
| 1338* | img_514.png | PDC |
| 1338* | img_301.png | PDC small |
| 1338* | img_154.png | Back small |
| 1338* | img_325.png | Tripoverview |
| 1338* | img_750.png | AirCare |
| 1338* | img_857.png | Interieur lighting |
| 1338* | img_656.png | Climatronic |
| 1338* | img_623.png | Energy consumption |
| 1409 & 1447 | img_638.png | Car |
| 1409 & 1447 | img_637.png | Car grey |
| 1409 & 1447 | img_464.png | Ecotrainer |
| 1409 & 1447 | img_465.png | Ecotrainer grey |
| 1409 & 1447 | img_552.png | TPMS |
| 1409 & 1447 | img_551.png | TPMS grey |
| 1409 & 1447 | img_550.png | TPMS all |
| 1409 & 1447 | img_605.png | PDC |
| 1409 & 1447 | img_391.png | PDC small |
| 1409 & 1447 | img_232.png | Back small |
| 1409 & 1447 | img_415.png | Tripoverview |
| 1409 & 1447 | img_842.png | AirCare |
| 1409 & 1447 | img_949.png | Interieur lighting |
| 1409 & 1447 | img_748.png | Climatronic |
| 1409 & 1447 | img_715.png | Energy consumption |

\* Not tested in the car in lack of downgrading possibilities. Some images are double in the firmwares so there is a chance that in older firmwares it didn't use the first one so you have to try it yourself.