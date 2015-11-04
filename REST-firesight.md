### HTTP REST firesight image processing service
The `/firesight` REST service processes saved/current images by location.
It uses the [/image](REST-images) and [/firestep](REST-firestep) REST services.

### Supported Protocols
Individual requests may return HTTP501 if resources are unavailable.

##### :arrow_right: GET `/firesight/default/image.jpg`
##### :arrow_right: GET `/firesight/raspistill/image.jpg`
##### :arrow_right: GET `/firesight/video0/image.jpg`
##### :arrow_right: GET `/firesight/video1/image.jpg`
Return most recently processed image output for designated camera at current location.

##### :arrow_right: GET `/images/default/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/raspistill/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/video0/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/video1/X1.001Y-2.002Z3.003.jpg`
Return most recent processed image of designated camera at designated location (1.001,-2.002,3.003).

##### :arrow_right: GET `/firesight/default/calc-offset`
##### :arrow_right: GET `/firesight/raspistill/calc-offset`
##### :arrow_right: GET `/firesight/video0/calc-offset`
##### :arrow_right: GET `/firesight/video1/calc-offset`
Capture and compare current designated camera image with
the saved image for the current location.
Return JSON object that defines the offset between two images.

### Reserved Protocols
The following URLs are reserved for future use as REST protocols

* (tbd)

### See Also
* [[REST-camera]]
* [[REST-firestep]]
* [[REST-images]]
