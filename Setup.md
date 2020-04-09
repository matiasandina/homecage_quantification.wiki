This page covers the installation of the software, including the installation of Raspbian as the Operating System of the Raspberry Pis.

## Table of contents

* [Download a raspbian image](Download-a-raspbian-image)
* [Install Raspbian on Raspberry Pi](#Install-Raspbian-on-Raspberry-Pi)
* [Install Software](#Install-Software)

## Download a raspbian image 

Go to the official repository and download a copy of the latest release.
Get this image into an SD card.

## Install Raspbian on Raspberry Pi

### Raspbian install

Follow raspbian wizard to setup timezone and language.
Connect to MIT network.
Check for updates (that will take a while).

### Enable all interfaces

Go to the menu (top left corner)

`Preferences >  Raspberry Pi Configuration`

Go to the Interfaces tab. Enable all of them.

## Install software

Open a terminal and run:

```
git clone https://github.com/matiasandina/homecage_quantification.git
```

### Install dependencies

Then, navigate into the newly created folder

```
cd homecage_quantification/
```

And start the setup for that computer by running.

```
bash setup.sh
```

This script will install necessary libraries and configuration for the project to run

### ssh setup

The last step of `setup.sh` will prompt you to connect to the central computer.

it will ask 

```
Are you sure you want to continue connecting (yes/no)?
```

Answer "yes". And then you will be asked for the choilab pc password.

After that, you should see the following message:

```
Number of key(s) added: 1

Now try logging into the machine with: "ssh choilab@10.93.6.88"
and check to make sure that only the key(s) you wanted were added.
```

You don't need to log in. You can close the terminal.
