### HTTP REST FireKue job service
The `/firekue` REST service lets you queue jobs for batch and/or steppable interactive execution.
FireKue adopts a subset of the REST protocols provided by <a href=https://github.com/Automattic/kue>kue</a>.
FireKue also has REST protocols for steppable execution that allow users to single-step
firenodejs jobs or simply execute them automatically.

#### Jobs
A job is a JSON object with the following fields:
<dl>
    <dt>id</dt>
    <dd>
        The job identifier is a monotonic increasing integer provided by FireKue itself on
        when a job is added to the queue
    </dd>
</dl>

#### Workers
The FireKue architecture supports multiple <em>workers</em>:
<ul>
    <li>each worker supports one or more job types
    <li>workers serialize execution and run one job at a time, step-by-step
</ul>
By default, FireKue supports a single worker, the <a href=https://github.com/firepick1/firenodejs/blob/dev/js/firekue/RESTworker.js>RESTworker</a>,
which executes one or more REST requests that comprise a single RESTworker job.

### Queueing Protocols
The following REST commands may fail with HTTP501 if the designated camera
is not available.

##### :arrow_right: POST `/firekue/job`
Add a job to the queue.Return JSON model describing default camera. Model attributes include:

* **available** is `true` when available

##### :arrow_right: GET `/camera/default/image.jpg`
Capture and return current image from default available camera chosen
by precedence:

1. **raspistill** has highest priority as a supported camera
1. **video1** for `/dev/video1` (e.g., laptop remote USB camera)
1. **video0** for `/dev/video0` (e.g., laptop built-in camera)

##### :arrow_right: GET `/camera/raspistill/image.jpg`
Capture and return current image from Raspberry Pi camera 

##### :arrow_right: GET `/camera/video0/image.jpg`
Capture and returns current image from `/dev/video0` camera

##### :arrow_right: GET `/camera/video1/image.jpg`
Capture and return current image from `/dev/video1` camera

### Reserved protocols
The following URLs are reserved for future use as REST protocols

* POST `/camera/model`
* POST `/camera/raspistill/model`
* POST `/camera/video0/model`
* POST `/camera/video1/model`

### See Also
* [[REST-firenodejs]]
