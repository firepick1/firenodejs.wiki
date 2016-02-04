### Match Crash Dummy Symbol (CDS)
The crash dummy symbol is a four quadrant calibration marker.
We use the "bwwb" or "first quadrant white" CDS marker for firenodejs.

<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/crash-dummy.png"/>

### Method
We use the [calc-fg-rect.json](https://github.com/firepick1/firenodejs/blob/release/0.8/json/calc-fg-rect.json)
FireSight pipeline to calculate the bounding rectangle of a foreground object.
The FireSight pipeline requires a saved image at the same location without any part. The
saved image is the background to subtract from the image with
the part. Background subtraction removes image pixels that haven't
changed, and ideally results in an image consisting only of the newly
attached part. Given the newly attached part image, we can easily
calculate the minimum bounding rectangle of the part, which gives:

* **x** the pixel x-coordinate of the center of the bounding rectangle
* **y** the pixel y-coordinate of the center of the bounding rectangle
* **length** is the size of the longest side of the part bounding rectangle in pixels
* **width** is the size of the shortest side of the part bounding rectangle in pixels
* **angle** the CW angle in degrees of the longest side of the part bounding rectangle from horizontal
* **points** the number of pixels in the part image

### Example; Detect text overlay
**Background**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb.jpg"/>

**Foreground**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb-firesight.jpg"/>

**CalcFgRect**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb-fg-rect.jpg"/>

* **x** 323.471
* **y** 65.7342
* **width** 30.5843
* **length** 145.516
* **angle** 2.2457
* **points** 1775

### Example: Detect dual-inline package

<a href="https://github.com/firepick1/firenodejs/wiki/images/CalcFgRect.png" >
<img src="https://github.com/firepick1/firenodejs/wiki/images/CalcFgRect.png" height=400px >
</a>
