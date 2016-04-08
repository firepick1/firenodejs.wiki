### Overview
Your factory robot will most likely be more accurate than your printer.
This isn't saying anything bad about your printer, it's just that it is
rare for a printing use case to require sub-mm accuracy. We, however,
do in fact need sub-mm accuracy to calibrate our factory robots.

Most printers are cartesian topology, which means that they will tend to
have horizontal and vertical distortion. We will use this to our advantage
and measure a _firenodejs&trade;_ grid printed on your printer. All _firenodejs&trade;_
grids have 80mm features that you can measure. As you can see from the
image, below, this printer prints a wee bit wide:

<a href="https://github.com/firepick1/firenodejs/wiki/images/mm80.jpg" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/mm80.jpg" height=200px >
</a>

By taking measurements of a large 80mm feature, we can scale the _firenodejs&trade;_
grid so that it is printed with full accuracy.

### Method
You should calibrate your printer before printing any _firenodejs&trade;_ grid.

1. Open the **/mesh** accordion and click **more...**
1. Set **mm80w** and **mm80h** both to `80`
1. Print the _XY Calibration Grid_
1. Measure the height and width of the blue rectangle, which is nominally 80x80mm
1. Set **mm80w** and **mm80h** to your measured values
1. Your printer should now be calibrated for printing grids
1. Re-print the _XY Calibration Grid_ and verify your printer calibration

IMPORTANT: Mechanical equipment is affected by thermal expansion. This means that you need
to _calibrate your printer each time you print a grid_. _Firenodejs&trade;_ will
remember your printer calibration, but that saved calibration may not apply to
the current printer configuration.
