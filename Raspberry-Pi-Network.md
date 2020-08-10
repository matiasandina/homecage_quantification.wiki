Each behavioral station will be controlled by a [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) and one camera will be used for quantifying movement using optic flow.

We gain access to the raspberries through the local network (using either SSH or VNC protocols). You can find VNC Viewer [here](https://www.realvnc.com/en/connect/download/viewer/). If you are trying to use VNC viewer from an Android device, you can find it on the play store.

Our aim is to setup the raspberries in a way that allows us to always know the mac address and IP of each Raspberry Pi. 

To setup the rasbperries, follow the information on [setup](https://github.com/matiasandina/homecage_quantification/wiki/Setup). 

After setup, every Raspberry Pi is scheduled to send mac and IP information to the central computer. We can use that information to visualize the experiment and control stations. 

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/raspi_IP.png)

## The App

A convenient way to view, control, and pool data from the network is using the app.

You can find the code for this Shiny app [on this repository](https://github.com/matiasandina/homecage_quantification/blob/master/rpi_network_app/app.R). You can run it from Rstudio or from a browser directly (use [this desktop entry](https://github.com/matiasandina/homecage_quantification/blob/master/desktop_entries/HomecageApp.desktop) for a quick double-click into the app shortcut!).

> **IMPORTANT:** This app must run from the folder that receives info from the units (e.g., `/home/choilab/raspberry_IP/`).


### Requirements

As of August 2020, these are the packages this app needs to run. Before trying it out, install the needed dependencies into R:

```
library(shiny)
# we need dplyr 0.8.99.9 version or older..
library(tidyverse)
library(DT)
library(shinyFiles)
```

### What it does

The app will allow you to:

1. See the information for the raspberry network
1. Remotely control each unit
1. Visualize whether each unit is online and access their stream
1. Print the RPi network info into `.csv` or `.pdf` formats
1. Pool movement data into a specified folder for a particular date
1. Pool thermal data for a particular date. Data will go into the designated folder in `send_thermal_data.py` (e.g., `/home/choilab/raspberry_IP/`).


![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/RPi_app_01.png)


![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/RPi_app_02.png)