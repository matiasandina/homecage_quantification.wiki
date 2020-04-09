> We are tracking activity using optic flow estimation and tossing all video. 

Why?

1. It gets the job done (general activity estimate).
1. It's computationally inexpensive. As of 2020, [DeepLabCut](http://www.mousemotorlab.org/deeplabcut) is still computationally expensive, we can't run it real time on a raspberry Pi 4.


## Quality control

TODO: add gif showing the movement quantification in open field 

An open field video is used as example. In this case, movement was calculated in two ways:

* Ground truth: quantification of the mouse movement using background subtraction technique.
* Inferred movement: quantification of the mouse movement using optic flow (`opt_flow.py`).

The inferred movement shows a similar pattern with the ground truth.

![](https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/QC/open_field/movement_velocity.png)

Another way to explore this, is looking at the cumulative movement during the trial.

<p align="center"> 
 <img src="https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/QC/open_field/p_distance.png" width="800">
</p>

Additionally, a correlation of the quantified movement for each timepoint yields a good linear relationship between both movement quantification methods. 

<p align="center"> 
 <img src="https://raw.githubusercontent.com/matiasandina/homecage_quantification/master/QC/open_field/corr_plot.png" width="600">
</p>
