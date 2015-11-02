### Overview
The `/camera` REST service captures and returns images from designated camera.

### REST protocol

##### :arrow_right: HTTP GET `/camera/model`
Return JSON model describing default camera.

##### :arrow_right: HTTP GET `/camera/default/image.jpg`
**HTTP GET ** captures and returns current image from default camera. Default camera is chosen 
from available cameras by precedence:

1. **raspistill** has highest priority as a supported camera
1. **video1** for `/dev/video1` (e.g., laptop remote USB camera)
1. **video0** for `/dev/video0` (e.g., laptop built-in camera)

##### :arrow_right: HTTP GET `/camera/raspistill/image.jpg`
Capture and return current image from Raspberry Pi camera 

##### :arrow_right:HTTP GET `/camera/video0/image.jpg`
Capture and returns current image from `/dev/video0` camera

##### :arrow_right: HTTP GET `/camera/video1/image.jpg`
Capture and return current image from `/dev/video1` camera
