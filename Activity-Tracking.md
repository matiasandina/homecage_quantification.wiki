> We are tracking activity using optic flow estimation and tossing all video. 

Why?

1. It gets the job done (general activity estimate).
1. It's computationally inexpensive. As of 2020, [DeepLabCut](http://www.mousemotorlab.org/deeplabcut) is still computationally expensive, we can't run it real time on a raspberry Pi 4.

### Rapsberry Pi

We gain access to the raspberries through the local network (either ssh or VNC). You can find VNC Viewer [here]. If you are trying to use VNC viewer from an Android device, you can find it on the play store.

Our aim is to setup the raspberries in a way that allows us to always know the mac address and IP of each Raspberry Pi. Every Raspberry Pi is scheduled to send this information to the central computer. We can use that information to visualize the experiment and perform  (see [Video Stream](#video-stream)). 

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/raspi_IP.png)

The proper way to setup this is detailed on [README.md](https://github.com/matiasandina/homecage_quantification/blob/master/README.md) for this repository. If you followed these steps, your configuration should be good to go.

