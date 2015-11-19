### HTTP REST firenodejs metadata service
The `/firenodejs` REST service maintains service metadata and data persistence.

### Supported Protocols
Individual requests may return HTTP501 if resources are unavailable.

##### :arrow_right: GET `/firenodejs/model`
Return service metadata

```JSON
{
    "version":{"major":0,"minor":4,"patch":0},
    "camera":{"name":"video0","width":640,"height":480,"source":"/dev/video0","msCapture":1500,"available":true},
    "firesight":{"available":true,"version":"0.14.9"},
    "firestep":{"available":false,"initialized":false,"writes":0,"reads":0,"driver":"firestep"},
    "images":{"available":true},
    "measure":{"available":true}
}
```

### Reserved Protocols
The following URLs are reserved for future use as REST protocols

* (tbd)

### See Also
* [[REST-camera]]
* [[REST-firestep]]
* [[REST-images]]
* [[REST-measure]]
* [[REST-firesight]]
