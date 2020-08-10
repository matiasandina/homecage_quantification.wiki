It is possible to run the whole experiment using GUIs.

If you are running thermal, first go to OpenMVIDE to [preview the thermal camera](https://github.com/matiasandina/homecage_quantification/wiki/Thermal-cameras#Preview).

Open the flowGUI (desktop icon provided on the `desktop_entries` folder).

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/docs_img/flowGUI.png)

This GUI will allow you to:

1. Trigger the start of thermal recording (if using the module)
1. Preview the color camera
1. Enter (and save) experimental data in a tabular format
1. Trigger the start of the streaming + optic flow activity quantification

Although the order of steps is somewhat logical, it's important that these steps are followed in order, to avoid running into problems. We have put some checks in there to make sure you enter info before starting an experiment.


## Stop

For now, to stop the experiment click on the terminal that opens with the GUI and do <kbd>Ctrl+C</kbd>.
You can later close the GUI. 