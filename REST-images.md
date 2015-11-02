### HTTP REST image workspace service
The `/images` REST service caches camera images
by camera and location. These images are stored
in RAM disk on the *firenodejs&trade;* server
and are therefore lost on system shutdown.

### Supported Protocols
Individual requests may return HTTP501 if resources are unavailable.

##### :arrow_right: GET `/images/location`
Return location string used to index images. For example,
if the current location is (1.001, -2.002, 3.003), then
the location string is:

```JSON
X1.001Y-2.002Z3.003
```

##### :arrow_right: GET `/images/default/image.jpg`
##### :arrow_right: GET `/images/raspistill/image.jpg`
##### :arrow_right: GET `/images/video0/image.jpg`
##### :arrow_right: GET `/images/video1/image.jpg`
Return saved image of designated camera at current location.

##### :arrow_right: GET `/images/default/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/raspistill/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/video0/X1.001Y-2.002Z3.003.jpg`
##### :arrow_right: GET `/images/video1/X1.001Y-2.002Z3.003.jpg`
Return saved image of designated camera at designated location (1.001,-2.002,3.003).

##### :arrow_left: POST `/images/default/image.jpg`
##### :arrow_left: POST `/images/raspistill/image.jpg`
##### :arrow_left: POST `/images/video0/image.jpg`
##### :arrow_left: POST `/images/video1/image.jpg`
Capture and save designated camera image for current location.

### Reserved Protocols
The following URLs are reserved for future use as REST protocols

* (tbd)

### See Also
* [[REST-camera]]
* [[REST-firestep]]
