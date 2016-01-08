### Read QR Code(s)
A [QR code](https://en.wikipedia.org/wiki/QR_code) is a square, 
machine readable black and white image
that compactly represents small amounts of text. QR codes
scale as needed with longer text and can be printed in various
sizes. The [FireSight QRDecode](https://github.com/firepick1/FireSight/wiki/op-QRDecode)
gives firenodejs the capability of reading QR codes seen by
the selected camera. Here is the QR code used for testing
firenodejs. It is 50 pixels square, which makes it easily
printed on a label printer as a 0.5" image.

**50x50 pixel QR code**<br>
<img src="https://github.com/firepick1/firenodejs/blob/dev/www/img/qr-waldo-50.png"/>

### Method
We use the [read-qr.json](https://github.com/firepick1/firenodejs/blob/dev/json/read-qr.json)
FireSight pipeline to read a QR code using the current image from the selected
camera. Pipeline output is a JSON array of recognized QR codes (if any).

* **x** the pixel x-coordinate of the center of the QR code
* **y** the pixel y-coordinate of the center of the QR code 
* **text** QR coded text
