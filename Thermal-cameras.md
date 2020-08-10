## Table of Contents
* [Assembly](#Assembly)
* [Install openmvIDE](#Install-openmvIDE)
* [Preview](#Preview)
* [Run experiment](#Run-experiment)
* [Stop experiment](#Stop-experiment)
* [Gather data](#Gather-data)
* [Troubleshooting](#Troubleshooting)

## Assembly
This project uses the following:

* [openMV cam H7](https://openmv.io/collections/cams/products/openmv-cam-h7)
* [openMV lepton module](https://openmv.io/collections/products/products/flir-lepton-adapter-module)
* [FLIR lepton 3.5](https://store.groupgets.com/products/flir-lepton-3-5)

To assemble, follow this video:

https://www.youtube.com/watch?v=qDi9bIkz8r4

Some nomenclature might help to clarify this page. There are 3 main parts

* openMV board -> holds SD card and performs computation, receives power through USB connected to Raspberry Pi
* openMV adaptor for lepton -> connects the lepton sensor and the openmv board
* Lepton 3.5 sensor -> captures thermal images

## Install openmvIDE

Follow steps in openmv website

https://openmv.io/pages/download

## Preview

We will use the openmvIDE to preview the camera and communicate with it.
The script that will be used to preview is `homecage_quantification/thermal_camera/preview_thermal.py`. We open this script on the openmvIDE to explore preview the thermal camera and setup the field of view.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/openmvide.png)

## Run experiment

The openmv board will run whatever `main.py` script is on the SD card on the board. `homecage_quantification/thermal_camera/main.py` is the script that we want to copy on that SD card. You can either copy it manually or through the openmvIDE. Unfortunately, we can't observe this script while is running using the openmvIDE (we will use the serial communication to trigger via python).

To effectively start the recording experiment, we use a trigger on python from the raspberry Pi.

We can trigger a run with

```
python3 start_thermal.py
```
This script is called from `flowGUI.py` to start the thermal camera.

The LED on the openMV board should go from blue to green and then start capturing images. Your data will be saved on the local SD card of the openMV board. A red pulse every 30 seconds will indicate that the camera is acquiring data.

## Stop experiment

To stop the recording, connect to the camera using the openmvIDE and do a reset.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/reset_openmv.png)

## Gather data

To pull the data, use the Shiny app.

## Troubleshooting

The openMV board can show signs of what's wrong with it using the LED.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/openmv_message.png)

