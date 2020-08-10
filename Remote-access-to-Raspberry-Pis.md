## The app

The [Raspberry Pi Network app](https://github.com/matiasandina/homecage_quantification/wiki/Raspberry-Pi-Network) integrates VNC control inside the browser. It's an easy and simple way to control the raspberries. For deeper understanding of what's under the hood, see next sections.

## Remote control using VNC

You can access any raspberry using VNC software. To connect to any computer,you will need the IP, user and password. This can be used to:

1. See the desktop/folders.
1. Remotely control the raspberry.
1. Transfer files from the raspberry to another computer.

> This is the preferred method to trigger the start of experiments.

## SSH

If you followed the installation properly, the raspberry should accept ssh and the central computer should have keys to receive data through ssh. You can ssh into any raspberry pi doing: 

```
ssh pi@ip_address
```

This will give you access to the terminal, but you will not be able to visualize anything going on.
