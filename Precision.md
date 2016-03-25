### Overview
<a href=https://en.wikipedia.org/wiki/Accuracy_and_precision>Precision</a> 
is a measure of <a href=https://en.wikipedia.org/wiki/Reproducibility>reproducibility</a>.
Precision is a prerequisite for accuracy. Without precision, a robot is
as useful as a neurosurgeon with hand tremors. 

Firenodejs&trade; measures XY precision using the [[DeltaMesh]]. 
Here, we display XYPrecision with the <i>tolerance palette</i>,
which uses brown shades to indicate values that exceed a desired tolerance.
The default XYTolerance is 0.2mm:

<a href="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/XYPrecision.png" height=200px >
</a>

The XYPrecision chart reveals that this robot, a FirePick Delta (FPD), 
is mostly precise within 0.2mm but has some shaky spots indicated by the
darker shades of brown.

### Method 

Firenodejs&trade; measures precision at each [[DeltaMesh]] vertex in
the region of interest (ROI) as follows:

#### Phase 1. Establish position baseline 
We first establish a position baseline by capturing images of the 4mm calibration
grid at each DeltaMesh ROI vertex.
Phase 1 takes about 30m and only needs to be repeated for precision measurement
if the processor has rebooted. Since the image store is in RAM disk,
all images are cleared when the system shuts down.

1. Place and secure 4mm calibration grid under effector camera.
1. Move effector to DeltaMesh ROI vertex
1. Save current camera image at vertex in the [image store](REST-images)

#### Phase 2. Calculate XYPrecision v.v. baseline
1. Move effector to DeltaMesh ROI vertex with saved image
1. Use [CalcOffset](REST-firesight) to calculate image xy-offset from baseline
1. Use [CalcGrid](REST-firestight) to calculate mm precision

