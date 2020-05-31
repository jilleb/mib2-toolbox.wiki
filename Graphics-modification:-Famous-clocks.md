# Graphics modification: Famous clocks

Find all needed files here:
[https://github.com/jilleb/mib2-toolbox/tree/master/Modifications/Graphics/Famous%20clocks]()

## Tribute to Bentley Breitling clock

![Breitling clock (384x384)](https://i.imgur.com/N0sOqZN.png)

Graphics for G13 units (clock backgrounds sized 384x384)

| Image  | Graphic |
| ------------- | ------------- |
| Clock center | ![Center](https://i.imgur.com/c7tY5no.png)  |
| Hours | ![Hours](https://i.imgur.com/DMCZB9I.png)  |
| Minutes| ![Minutes](https://i.imgur.com/XBBTTAG.png)  |
| Seconds| ![Seconds](https://i.imgur.com/SP01Bjr.png)  |
| Background| ![Background](https://i.imgur.com/TZZ5akc.png)  |



***

## Tribute to Rolex Explorer

![Rolex Explorer tribute (384x384)](https://i.imgur.com/SI2esFS.png)

Graphics for G13 units (clock backgrounds sized 384x384)

| Image  | Graphic |
| ------------- | ------------- |
| Clock center | ![Center](https://i.imgur.com/hX4t5WX.png)  |
| Hours | ![Hours](https://i.imgur.com/h3sRWYE.png)  |
| Minutes| ![Minutes](https://i.imgur.com/ZeWiEpH.png)  |
| Seconds| ![Seconds](https://i.imgur.com/gst2c7s.png)  |
| Background| ![Background](https://i.imgur.com/UWc4Mri.png)  |

***

## Tribute to TAG Heuer Carrera Calibre 5

![TAG Heuer (384x384)](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_example.png?raw=true)


Graphics for G13 units (clock backgrounds sized 384x384)

| Image  | Graphic |
| ------------- | ------------- |
| Clock center | ![Center](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_center.png?raw=true)  |
| Hours | ![Hours](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_hours.png?raw=true)  |
| Minutes| ![Minutes](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_minutes.png?raw=true)  |
| Seconds| ![Seconds](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_seconds.png?raw=true)  |
| Background| ![Background](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_background.png?raw=true)  |



***
## Tribute to Командирские watches:

![Командирские (384x384)](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/komandirskie_example.png?raw=true)


Graphics for G13 units (clock backgrounds sized 384x384)

| Image  | Graphic |
| ------------- | ------------- |
| Clock center | ![Center](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/tagheuer_center.png?raw=true)  |
| Hours | ![Hours](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/komandirskie_hours.png?raw=true)  |
| Minutes| ![Minutes](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/komandirskie_minutes.png?raw=true)  |
| Seconds| ![Seconds](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/komandirskie_seconds.png?raw=true)  |
| Background| ![Background](https://github.com/jilleb/mib2-toolbox/blob/master/Modifications/Graphics/Famous%20clocks/komandirskie_background.png?raw=true)  |

***

## How to use
- Dump the skin files from the Green Menu by using the MIB2-Toolbox
- Put the SD-card with the dumps in your computer.
- Extract the images.mcf from your Skin folder, using the extract-mcf.py tool
- Find the graphics you want to replace. The number of this image is different for each skin and firmware version!
- Check if the original background graphics are 384x384. If this is not the case, you need to resize the graphics.  See the table below for the right resolutions for each image/firmware type
- Replace the background, seconds/minutes/hours hand graphics (see the table below which graphic is which number on which firmware) by the graphics shown up here
- Repack the images.mcf by using the compress-mcf.py tool
- Put the new images.mcf on the SD-card, in the right folder.
- Install it by using the Green Menu toolbox.
- Enjoy



## Firmware versions, skins and image properties

In this table you will find the right ID for each of the graphics. It could be your graphic needs resizing for your specific firmware. See the correct resolution down here. Note: G13 = MIB2.5 (9.2" screen), G11 = MIB2 (8" screen). G11 has lower resolutions.

| Firmware  | Skin number | Image file| Description | Resolution |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| VW 1367 (G13) | skin 1  | img_2475.png |  Clock 1 background  | 384 x 384 |
| VW 1367 (G13) | skin 1  | img_2476.png |  Clock 2 background  | 384 x 384 |
| VW 1367 (G13) | skin 1  | img_2480.png |  Clock 3 background  | 384 x 384 |
| VW 1367 (G13) | skin 1  | img_1046.png |  Clock 1 center  | 58 x 58 |
| VW 1367 (G13) | skin 1  | img_1047.png |  Clock 2 center  | 58 x 58 |
| VW 1367 (G13) | skin 1  | img_1048.png |  Clock 3 center  | 58 x 58 |
| VW 1367 (G13) | skin 1  | img_2161.png |  Clock 1 seconds  | 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2164.png |  Clock 2 seconds  | 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2167.png|  Clock 3 seconds  | 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2162.png |  Clock 1 minutes| 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2165.png |  Clock 2 minutes| 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2168.png|  Clock 3 minutes| 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2163.png |  Clock 1 hours| 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2166.png |  Clock 2 hours| 58 x 384 |
| VW 1367 (G13) | skin 1  | img_2169.png|  Clock 3 hours| 58 x 384 |
| VW 1187 (G11) | skin 1  | img_2261.png |  Clock 1 background  | 285 x 286 |
| VW 1187 (G11) | skin 1  | img_2262.png |  Clock 2 background  | 285 x 286 |
| VW 1187 (G11) | skin 1  | img_2266.png |  Clock 3 background  | 285 x 286 |
| VW 1187 (G11) | skin 1  | img_1049.png |  Clock 1 center  | 42 x 42 |
| VW 1187 (G11) | skin 1  | img_1050.png |  Clock 2 center  | 42 x 42 |
| VW 1187 (G11) | skin 1  | img_1051.png |  Clock 3 center  | 42 x 42 |
| VW 1187 (G11) | skin 1  | img_1979.png |  Clock 1 seconds  | 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1982.png |  Clock 2 seconds  | 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1985.png|  Clock 3 seconds  | 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1980.png |  Clock 1 minutes| 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1983.png |  Clock 2 minutes| 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1986.png|  Clock 3 minutes| 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1981.png |  Clock 1 hours| 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1984.png |  Clock 2 hours| 42 x 286 |
| VW 1187 (G11) | skin 1  | img_1987.png|  Clock 3 hours| 42 x 286 |
| Seat 1447 (G11) | skin 4  | img_1905.png |  Clock 1 background  | 287 x 287 |
| Seat 1447 (G11) | skin 4  | not available |  Clock 1 center | - |
| Seat 1447 (G11) | skin 4  | not available |  Clock 1 hours | - |
| Seat 1447 (G11) | skin 4  | not available |  Clock 1 seconds | - |
| Seat 1447 (G11) | skin 4  | img_1907.png |  Clock 2 background  | 287 x 287 |
| Seat 1447 (G11) | skin 4  | img_681.png |  Clock 2 center | 43 x 43 |
| Seat 1447 (G11) | skin 4  | img_1487.png |  Clock 2 hours | 43 x 287 |
| Seat 1447 (G11) | skin 4  | img_1488.png |  Clock 2 minutes | 43 x 287 |
| Seat 1447 (G11) | skin 4  | img_1485.png |  Clock 2 seconds | 43 x 287 |
| Seat 1447 (G11) | skin 4  | img_1906.png |  Clock 3 background  | 287 x 287 |
| Seat 1447 (G11) | skin 4  | not available |  Clock 3 center | - |
| Seat 1447 (G11) | skin 4  | img_1477.png |  Clock 3 hours | 42 x 287 |
| Seat 1447 (G11) | skin 4  | img_1476.png |  Clock 3 minutes | 42 x 287 |
| Seat 1447 (G11) | skin 4  | not available |  Clock 3 seconds | - |
| Seat 1447 (G11) | skin 4  | img_1902.png |  Clock 4 background  | 287 x 287 |
| Seat 1447 (G11) | skin 4  | img_680.png |  Clock 4 center | 43 x 43 |
| Seat 1447 (G11) | skin 4  | img_1485.png |  Clock 4 hours | 43 x 287 |
| Seat 1447 (G11) | skin 4  | img_1484.png |  Clock 4 minutes | 43 x 287 |
| Seat 1447 (G11) | skin 4  | img_1483.png |  Clock 4 seconds | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1906.png |  Clock 1 background  | 287 x 287 |
| Seat 1409 (G11) | skin 4  | not available |  Clock 1 center | - |
| Seat 1409 (G11) | skin 4  | not available |  Clock 1 hours | - |
| Seat 1409 (G11) | skin 4  | not available |  Clock 1 seconds | - |
| Seat 1409 (G11) | skin 4  | img_1908.png |  Clock 2 background  | 287 x 287 |
| Seat 1409 (G11) | skin 4  | img_681.png |  Clock 2 center | 43 x 43 |
| Seat 1409 (G11) | skin 4  | img_1489.png |  Clock 2 hours | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1488.png |  Clock 2 minutes | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1487.png |  Clock 2 seconds | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1907.png |  Clock 3 background  | 287 x 287 |
| Seat 1409 (G11) | skin 4  | not available |  Clock 3 center | - |
| Seat 1409 (G11) | skin 4  | img_1478.png |  Clock 3 hours | 42 x 287 |
| Seat 1409 (G11) | skin 4  | img_1477.png |  Clock 3 minutes | 42 x 287 |
| Seat 1409 (G11) | skin 4  | not available |  Clock 3 seconds | - |
| Seat 1409 (G11) | skin 4  | img_1903.png |  Clock 4 background  | 287 x 287 |
| Seat 1409 (G11) | skin 4  | img_680.png |  Clock 4 center | 43 x 43 |
| Seat 1409 (G11) | skin 4  | img_1486.png |  Clock 4 hours | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1485.png |  Clock 4 minutes | 43 x 287 |
| Seat 1409 (G11) | skin 4  | img_1484.png |  Clock 4 seconds | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1905.png |  Clock 1 background  | 287 x 287 |
| Seat 1338 (G11) | skin 4  | not available |  Clock 1 center | - |
| Seat 1338 (G11) | skin 4  | not available |  Clock 1 hours | - |
| Seat 1338 (G11) | skin 4  | not available |  Clock 1 seconds | - |
| Seat 1338 (G11) | skin 4  | img_1907.png |  Clock 2 background  | 287 x 287 |
| Seat 1338 (G11) | skin 4  | img_681.png |  Clock 2 center | 43 x 43 |
| Seat 1338 (G11) | skin 4  | img_1487.png |  Clock 2 hours | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1486.png |  Clock 2 minutes | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1485.png |  Clock 2 seconds | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1906.png |  Clock 3 background  | 287 x 287 |
| Seat 1338 (G11) | skin 4  | not available |  Clock 3 center | - |
| Seat 1338 (G11) | skin 4  | img_1476.png |  Clock 3 hours | 42 x 287 |
| Seat 1338 (G11) | skin 4  | img_1477.png |  Clock 3 minutes | 42 x 287 |
| Seat 1338 (G11) | skin 4  | not available |  Clock 3 seconds | - |
| Seat 1338 (G11) | skin 4  | img_1902.png |  Clock 4 background  | 287 x 287 |
| Seat 1338 (G11) | skin 4  | img_680.png |  Clock 4 center | 43 x 43 |
| Seat 1338 (G11) | skin 4  | img_1484.png |  Clock 4 hours | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1483.png |  Clock 4 minutes | 43 x 287 |
| Seat 1338 (G11) | skin 4  | img_1482.png |  Clock 4 seconds | 43 x 287 |
| Skoda 1440 (G13) | skin 1  | img_2148.png |  Clock 1 background  | 384 x 384 |
| Skoda 1440 (G13) | skin 1  | img_899.png |  Clock 1 center  | 58 x 58 |
| Skoda 1440 (G13) | skin 1  | img_1750.png |  Clock 1 seconds  | 58 x 384 |
| Skoda 1440 (G13) | skin 1  | img_1751.png |  Clock 1 minutes| 58 x 384 |
| Skoda 1440 (G13) | skin 1  | img_1752.png |  Clock 1 hours| 58 x 384 |
| Skoda 1440 (G13) | skin 1  | img_2146.png |  Clock 3 background  | 384 x 384 |
| Skoda 1440 (G13) | skin 1  | img_901.png |  Clock 3 center  | 58 x 58 |
| Skoda 1440 (G13) | skin 1  | not available |  Clock 3 seconds  | - |
| Skoda 1440 (G13) | skin 1  | img_1748.png |  Clock 3 minutes| 58 x 384 |
| Skoda 1440 (G13) | skin 1  | img_1749.png |  Clock 3 hours| 58 x 384 |
| Skoda 1163 (G13) | skin 1  | img_2155.png |  Clock 1 background  | 384 x 384 |
| Skoda 1163 (G13) | skin 1  | img_901.png |  Clock 1 center  | 58 x 58 |
| Skoda 1163 (G13) | skin 1  | img_1750.png |  Clock 1 seconds  | 58 x 384 |
| Skoda 1163 (G13) | skin 1  | img_1751.png |  Clock 1 minutes| 58 x 384 |
| Skoda 1163 (G13) | skin 1  | img_1752.png |  Clock 1 hours| 58 x 384 |
| Skoda 1163 (G13) | skin 1  | img_2153.png |  Clock 3 background  | 384 x 384 |
| Skoda 1163 (G13) | skin 1  | img_900.png |  Clock 3 center  | 58 x 58 |
| Skoda 1163 (G13) | skin 1  | not available |  Clock 3 seconds  | - |
| Skoda 1163 (G13) | skin 1  | img_1748.png |  Clock 3 minutes| 58 x 384 |
| Skoda 1163 (G13) | skin 1  | img_1749.png |  Clock 3 hours| 58 x 384 |

