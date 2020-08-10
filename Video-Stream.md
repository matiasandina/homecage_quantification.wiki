It is possible to stream the camera view to a local network, so that each station can be visualized by other computers in the network (via IP). To accomplish this, proper setup is needed. Mainly:

### Checking things

1. A raspberry Pi that was configured using `setup.sh` and will thus send MAC and IP address every minute to the central computer. [see how to setup](https://github.com/matiasandina/homecage_quantification/wiki/Setup)
1. A "central" computer with static IP, henceforth *central computer*. [See static IP config]()
1. A folder on the central computer with the proper information for each raspberry (MAC address and IP). By default, assign this folder to `~/Raspberry_IP`. [See Raspberry Network](https://github.com/matiasandina/homecage_quantification/wiki/Raspberry-Pi-Network) 

### Visualizing the feed

The stream will produce images that look like this one.
![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/stream_example.png)

Because the stream is going through the local network, any device with 1) IP address, 2) Port, and 3) Username/Password will be able to see the stream of any camera.

There are several ways you can find this information.

### Recommended way: use the app!

See [How to run an experiment using the GUI](https://github.com/matiasandina/homecage_quantification/wiki/How-to-run-an-experiment-using-the-GUI)


### Possible but not recommended

Each Raspberry Pi will send its information to `~/Raspberry_IP/mac_address`. Go folder by folder looking for the `.txt` file with mac and IP information. Use the IP information and port to log into the stream using a web browser. 


