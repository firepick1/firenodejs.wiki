### Overview
<a href=https://en.wikipedia.org/wiki/Accuracy_and_precision>Precision</a> 
is a measure of <a href=https://en.wikipedia.org/wiki/Reproducibility>reproducibility</a>.
Precision is a prerequisite for accuracy. Without precision, a robot is
as useful as a neurosurgeon with severe hand tremors. 

Firenodejs&trade; measures XY precision using the [[DeltaMesh]]. 
Here, we display XYPrecision with the <i>tolerance palette</i>,
which uses brown shades to indicate XYPrecision values that 
exceed the XYTolerance (default 0.2mm).

<a href="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision-lvl0.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision-lvl0.png" height=200px >
</a>
<a href="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision-lvl1.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision-lvl1.png" height=200px >
</a>

Since the DeltaMesh is 3D, this XYPrecision chart has two layers. Z-layer 0 is shown on the left and
z-layer 1 is shown on the right. Layer 1 is about 3mm higher than layer 1.

This XYPrecision chart reveals that the robot in question, a FirePick Delta (FPD), 
has an average precision of &#x03bc;=0.085mm (good!) but has some
shaky, imprecise spots indicated by the darker shades of brown.
The precision error at these imprecise vertexes exceeds 0.8mm (bad!).
Given this chart, an operator would have the following options:

* avoid imprecise area for PnP
* only place SMT parts with large pads separated widely (e.g., large resistors)
* address the imprecision by replacing or fixing imprecise joints

Precision measurement is a diagnostic tool. It does not fix anything or
calibrate anything. Precision measurement simply evaluates your robot
so that you can determine the envelope of utility.
For a new and untried robot, you should measure precision at different
times of the day, since temperatures changes affect precision.
Also, since the precision measurement is statistical, the more you measure
precision, the better idea you will have about your robot's capabilities.

### Method 

We use Firenodejs&trade; to measure precision at each [[DeltaMesh]] vertex in
the region of interest (ROI) as follows:

* Phase 1. Establish position baseline
* Phase 2. Calculate XYPrecision v.v. baseline

Phase 1 captures baseline images at each DeltaMesh vertex and only needs to
be repeated if the saved images are cleared (which happens on system shutdown).
Phase 2 uses CalcOffset to compare other images taken at the same vertex
with the baseline image for that vertex. An image offset of (0,0) is ideal, since
it indicates the robot returned to exactly the same position as the baseline image.
Precision decreases as the image offset increases.

### Phase 1. Establish position baseline 
We first establish a position baseline by capturing images of the 4mm calibration
grid at each DeltaMesh ROI vertex.
Phase 1 takes about 30m and only needs to be repeated for precision measurement
if the processor has rebooted. Since the image store is in RAM disk,
all images are cleared when the system shuts down.

<a href="https://github.com/firepick1/firenodejs/wiki/images/SaveROI-images.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/SaveROI-images.png" height=200px >
</a>

1. Place and secure 4mm calibration grid under effector camera.
1. Click <i>Save camera ROI images</i> to create FireKue jobs
1. Run FireKue jobs (about 30m)

#### Phase 2. Calculate XYPrecision v.v. baseline
1. Move effector to DeltaMesh ROI vertex with saved image
1. Use [CalcOffset](REST-firesight) to calculate image xy-offset from baseline
1. Use [CalcGrid](REST-firestight) to calculate mm precision

