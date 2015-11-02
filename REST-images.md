### HTTP REST image-location repository service
The `/images` REST service stores camera images
indexed by location. 

### Supported Protocols

##### :arrow_right: GET `/images/default/image.jpg`
##### :arrow_right: GET `/images/raspitstill/image.jpg`
##### :arrow_right: GET `/images/video0/image.jpg`
##### :arrow_right: GET `/images/video1/image.jpg`
Return saved image of designated camera at current location.

##### :arrow_left: POST `/images/`*camera*`/image.jpg`
Capture and save designated camera image indexed by current location.

### Reserved Protocols
The following URLs are reserved for future use as REST protocols

* POST `/firestep/model`

### See Also
* [[REST-camera]]
* [[REST-firestep]]
