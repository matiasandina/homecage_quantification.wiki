> We are tracking activity using optic flow estimation and tossing all video. 

Why?

1. It gets the job done (general activity estimate).
1. It's computationally inexpensive. As of 2020, [DeepLabCut](http://www.mousemotorlab.org/deeplabcut) is still computationally expensive, we can't run it real time on a raspberry Pi 4.

