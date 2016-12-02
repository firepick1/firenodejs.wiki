### HTTP REST motion control service
The `/position` REST service provides access to a 
[FireStep motion controller](https://github.com/firepick1/FireStep/wiki)

### Supported Protocols

##### :arrow_right: GET `/position/model`
Return JSON model of FireStep controller. Model attributes include:

* **available** is `true` when available
* **mpo** is machine position
* **id** is machine identification
* etc.

##### :arrow_left: POST `/position`
Execute JSON FireStep request and return JSON response.

##### :arrow_right: GET `/position/history`
Return JSON array of most recent request/response pairs

### Reserved Protocols
The following URLs are reserved for future use as REST protocols

* POST `/position/model`

### See Also
* [[REST-firenodejs]]
