The thermal camera will be running from an openMV board and a Lepton 3.5 module.
We can trigger a run with

```
python3 start_thermal.py
```
The LED on the openMV board should go from blue to green and then start capturing images. Your data will be saved on the local SD card of the openMV board.