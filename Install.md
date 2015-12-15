### Prerequisites
You must have:

* [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [Linux](https://github.com/firepick1/firenodejs)

### Install
To install firenodejs for the first time, open up a console window:

```bash
cd ~
git clone https://github.com/firepick1/firenodejs
cd firenodejs
scripts/install.sh
```

To expedite installation, make sure that you have hardwired ethernet
for best speed. The install pulls in a lot of node modules.

### Update
To update an installed firenodejs, open up a console window: 

```bash
cd ~/firenodejs
git pull
scripts/install.sh
```

### Play
Open up a console window in the `firenodejs` directory
and let's launch **firenodejs**:

```bash
node js/server.js
```

Open up a browser to see the *firenodejs* web page. Here we assume that
you have installed on a [[Raspberry Pi]]:

* [http://raspberrypi:8080/](http://raspberrypi:8080/)

The *firenodejs* server automatically maintains a model of the FireStep controller state that
you can view quickly:

* [http://raspberrypi:8080/firestep/model](http://raspberrypi:8080/firestep/model)

The *firenodejs* server provides access to your Raspberry Pi camera:

* [http://raspberrypi:8080/camera/image.jpg](http://raspberrypi:8080/camera/image.jpg)

Congratulations! You're DONE. 

### See Also

* [Raspberry Pi instructions](Raspberry Pi)

### FAQ

* **Why port 8080?** The standard HTTP port 80 is below 1024 and normally off-limits to normal users.
There are many solutions to this problem. The ugliest solution (because root should never run a web server) is to do this:

```bash
sudo node js/server.js
```

