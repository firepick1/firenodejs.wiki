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
scripts/startup.sh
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

### Use Cases
Once you are comfortable launching firenodejs, you can explore additional use cases.

#### Command line options
To see a list of available firenodejs command line options:

```bash
./node js/server.js --help
```

#### Launch firenodejs on computer startup
You can configure your computer to launch firenodejs automatically on startup.
The exact command will differ by Linux system, but on Raspberry Pi,
you can edit `/etc/rc.local` as root to add a line like the following:

```bash
sudo -u pi /home/pi/dev/firenodejs/scripts/startup.sh
```

NOTE: The example above assumes that you installed firenodejs in /home/pi/dev/firenodejs. Amend the command as necessary for your machine.

Now, when you turn everything on, firenodejs will launch automatically.

#### Mock FireStep
FireStep and real machines don't execute commands instantly. The real world just is that way.
If you don't need a real machine and just want to exercise firenodejs by itself, you 
can use a mock FireStep driver.

* **mock-fpd** Rotary delta (FPD) mock FireStep driver
```bash
scripts/startup.sh --mock-fpd
```

* **mock-xyz** XYZ cartesian mock FireStep driver
```bash
scripts/startup.sh --mock-xyz
```

#### Logs, Maintenance and Debugging
The startup.sh script appends nodejs output to `firenodejs.log`. If you want to see it on
the console, launch a background job to echo log output to your screen:

```bash
tail -F firenodejs.log&
```

The log is normally terse. If you want more detailed information try this:

```bash
scripts/startup.sh --verbose
```

Browser logging is also available via the Javascript console. Most web browsers have "Developer Tools" (or similar feature) that allow you to see the Javascript console.

### See Also

* [Raspberry Pi instructions](Raspberry Pi)

### FAQ

* **Why port 8080?** The standard HTTP port 80 is below 1024 and normally off-limits to normal users.
There are many solutions to this problem. The ugliest solution (because root should never run a web server) is to do this:

```bash
sudo ./node js/server.js
```

* **How do I kill all firenodejs processes?** The following script will terminate all firenodejs processes:

```bash
scripts/shutdown.sh
```

* **What about Apple Macintosh?** Macs are based on Unix, so it should (?) be possible to run firenodejs on a Mac,
although Karl uses a ChromeBook and can't really help there...

* **What about Microsoft Windows?** nodejs does run on Microsoft Windows, 
and it should be feasible to eventually run firenodejs on Windows. 
However, given quality of life issues, that is low priority. Perhaps in Karl's next lifetime,
Windows won't exist and this won't be an issue.
