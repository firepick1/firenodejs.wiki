### Overview
The <a href=https://github.com/firepick1/firenodejs/blob/master/www/js/shared/DeltaMesh.js>DeltaMesh</a>
is a <a href=https://en.wikipedia.org/wiki/Types_of_mesh#Tetrahedron>tetrahedral mesh</a>
or <i>tetramesh</i>. Tetrameshes are used extensively for 3D modeling.
A single tetrahedron provides linear interpolation of vertex data for any
enclosed point via barycentric coordinate conversion. Therefore, a mesh of
tetrahedra that fully spans a 3D volume can be used to interpolate data throughout
that volume. Tetrameshes can also be <i>refined</i> as necessary for greater
interpolation resolution and therefore greater accuracy.

FirePick Delta (FPD) is a non-linear robot that works in three dimensions. In addition,
FPD non-linearity is such that it is difficult to model exactly. 
Although delta kinematic equations are readily
available, these kinematic models tend to rely on idealistic 3-fold symmetry and often assume
that similar parts are in fact identical in dimension. The real world rarely obliges such assumptions
and the result is a machine that moves precisely but not as the kinematic model predicts.
Indeed, all uncorrected FPDs will exhibit errors of as much as several millimetres at the 
limits of motion away from the central z-axis. The most common remark new FPD owners will
utter is how they see "bowl shaped error around the z-axis".

Although it would be possible to painstakingly construct an asymmetric kinematic model
for a rotational delta robot, such an endeavor would result in a vast number of coefficients
that need to be measured. A simpler approach is to just use a tetramesh to model the
3D error vector field for all interpolable data. 
The tetramesh provides a simple tradeoff--if you want more accuracy,
measure more tetramesh vertices. If you want faster calibration, measure fewer tetramesh
vertices. This is how we use the DeltaMesh for FPD and why it
features prominently in the <i>firenodejs</i> web application.

### DeltaMesh variables
A tetramesh is a just grid of tetrahedra vertices. For proper interpolation, all vertices
should have interpolable data. Such data can be either measured directly or calculated
from the measured values. For example, we measure data such as the following for FPD:

* **GridCellW** is the average horizontal separation of grid cells measured by [CalcGrid](Help-CalcGrid)
* **GridCellH** is the average vertical separation of grid cells measured by [CalcGrid](Help-CalcGrid)

Measuring cell width and height is very helpful in calibrating the FPD movement in the z-direction
(i.e., up/down). As the effector gets closer to the grid, the cells loom larger. As the 
effector rises above the grid, the cell width and height shrink. From perspective geometry,
we have a simple relationship:

  <p align="center">PerspectiveRatio = &#x0394;z / &#x0394;GridCellW = &#x0394;z / &#x0394;GridCellH</p>


### ScanROI

<a href="https://github.com/firepick1/firenodejs/wiki/images/mesh-scanroi.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/mesh-scanroi.png" height=400px >
</a>

