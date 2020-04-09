## Table of Contents

* [Folders closing on raspberry pi](#folders-closing-on-raspberry-pi)
* [OpenmvIDE install on raspberry pi 4](#OpenmvIDE-install-on-raspberry-pi-4)
* [Create a desktop shortcut for openmvIDE](#Create-a-desktop-shortcut-for-openmvIDE)

## Folders closing on raspberry pi

This can be solved by doing a distribution upgrade. Followed by a reboot.

```
sudo apt-get dist-upgrade 
sudo reboot now
```

## OpenmvIDE install on raspberry pi 4

The install of openmvIDE can give some errors. 

This is because the raspberries are likely needing extra libraries to be able to work. From a terminal, do:

```
sudo apt-get install libgles2-mesa-dev -y
sudo apt-get install libpng-dev
sudo apt-get install libpng12-dev -y
sudo apt-get install qt5-default -y
sudo apt-get install libts-dev -y
```

Then, from the openmv folder, do install

```
bash setup.sh
```

## Create a desktop shortcut for openmvIDE

To create a desktop shortcut do:

`nano ~/Desktop/openmvide.desktop`

And enter the following content

```
[Desktop Entry]
Type=Application
Comment=openmvIDE
Name=openmvIDE
Exec=/home/pi/openmvide/bin/openmvide.sh
Icon=/home/pi/openmvide/openmv-logo.jpg
Terminal=false
Categories=Utility
StartupNotify=true
```
Press <kb>Ctrl</kb><kb>O</kb> and press <kb>Enter</kb> to write the file to `openmvide.desktop`. <kb>Ctrl</kb><kb>X</kb> to exit nano.

To get the icon to show up, download from here and save it using:

```
curl https://cdn.shopify.com/s/files/1/0803/9211/products/brand_logo_grande.jpg?v=1492970647 > /home/pi/openmvide/openmv-logo.jpg 
```
This should create a desktop icon for openmvIDE.

TODO:add picture here