All desktop entries are files named `file.desktop`, which are basically text files that point to a script and an image, to be shown in the Desktop of the Raspberry Pi and ease general software usage through quick access to the GUIs.

The general idea is to copy the . We can do this manually or from the terminal as below (example shown for  `flowGUI.desktop`).

```
cp /home/pi/homecage_quantification/desktop_entries/flowGUI.desktop  /home/pi/Desktop/flowGUI.desktop
```

## Dialogue asking to execute
When you put entries into Desktop and try to open the files, you will receive a notification asking whether you want to actually open it or execute it on terminal. This is the behavior by default in Raspbian. We always want to execute so we can go and change that in the preferences. To do so:

```
In Filemanager

[Edit] --> [Preferences] --> [General]

[x] Don't ask options on launch executable file
```
Here's how the dialogue looks like

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/launch_executable.png)
