### Calculate Foreground Bounding Rectangle
The foreground bounding rectangle is useful to determine the position
and orientation of a part being held by the effector SMT nozzle.
To calculate the bounding rectangle of a foreground object, we
need a saved image at the same location without any part. The
saved image is the background we subtract from the image with
the part. Background subtraction removes image pixels that haven't
changed, and ideally results in an image consisting only of the newly
attached part. Given the newly attached part image, we can easily
calculate the minimum bounding rectangle of the part, which gives:

* **x** the pixel x-coordinate of the center of the bounding rectangle
* **y** the pixel y-coordinate of the center of the bounding rectangle
* **width** the width of the part in pixels
* **height** the height of the part in pixels
* **angle** the angle of the part in pixels
* **points** the number of pixels in the part image

### Example
**Background**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb.jpg"/>

**Foreground**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb-firesight.jpg"/>

**CalcFgRect**
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/pcb-fg-rect.jpg"/>

* **x** 323.471
* **y** 65.7342
* **width** 30.5843
* **height** 145.516
* **angle** -87.7543
* **points** 1775


