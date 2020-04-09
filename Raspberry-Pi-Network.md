Each behavioral station will be controlled by a [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/) and one camera will be used for .

We gain access to the raspberries through the local network (using either SSH or VNC protocols). You can find VNC Viewer [here](https://www.realvnc.com/en/connect/download/viewer/). If you are trying to use VNC viewer from an Android device, you can find it on the play store.

Our aim is to setup the raspberries in a way that allows us to always know the mac address and IP of each Raspberry Pi. 

The proper way to setup this is detailed on [README.md](https://github.com/matiasandina/homecage_quantification/blob/master/README.md) for this repository. If you followed these steps, your configuration should be good to go.

After setup, every Raspberry Pi is scheduled to send mac and IP information to the central computer. We can use that information to visualize the experiment and perform. 

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/raspi_IP.png)

## The App

A convenient way to view, control, and pool data from the network is using the app (wrote in R Shiny).

TODO: add app picture & function here