## Table of Contents
* [Assemble](#Assemble)
* [Install openmvIDE](#Install-openmvIDE)
* [Preview](#Preview)
* [Run experiment](#Run-experiment)
* [Stop experiment](#Stop-experiment)
* [Gather data](#Gather-data)

## Assemble

## Install openmvIDE

## Preview

We will use the openmvIDE to preview the camera and communicate with it.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/openmvide.png)

## Run experiment

The thermal camera will be running from an openMV board and a Lepton 3.5 module.
We can trigger a run with

```
python3 start_thermal.py
```
The LED on the openMV board should go from blue to green and then start capturing images. Your data will be saved on the local SD card of the openMV board.

## Stop experiment

To stop the recording, connect to the camera using the openmvIDE and do a reset.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/reset_openmv.png)

## Gather data

To pull the data, use the Shiny app.