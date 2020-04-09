We will use the openmvIDE to preview the camera and communicate with it.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/openmvide.png)

The thermal camera will be running from an openMV board and a Lepton 3.5 module.
We can trigger a run with

```
python3 start_thermal.py
```
The LED on the openMV board should go from blue to green and then start capturing images. Your data will be saved on the local SD card of the openMV board.

To stop the recording, connect to the camera using the openmvIDE and do a reset.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/reset_openmv.png)

To pull the data, use the Shiny app.