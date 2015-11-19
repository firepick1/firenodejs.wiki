<img src="https://github.com/firepick1/firenodejs/wiki/images/firenodejs-alpha.png" >
<br>
<i>DIY web-ware for building semi-autonomous vision-capable factory robots</i>

* `firenodejs`&trade; is a stand-alone web application for measuring and calibrating vision-capable factory robots
* `firenodejs`&trade; is a REST facade for applications such as <a href=http://openpnp.org/>OpenPnP (planned)</a>

<h3>Services</h3>
As a REST facade, `firenodejs`&trade; integrates the following individual REST services:

<dl class="dl-horizontal">
    <dt><samp>/firenodejs</samp></dt>
    <dd>REST service for service meta-data and integration facade.</dd>
    <dt><samp>/camera</samp></dt>
    <dd>REST service for image acquisition. Supports <samp>raspistill</samp> as well as USB cameras</dd>
    <dt><samp>/firestep</samp></dt>
    <dd>REST service for motion control. High-level
        <a href="https://github.com/firepick1/FireStep/wiki" target="_blank">FireStep&trade;</a>
        driver generates application-specific complex 
        <a href="http://www.springer.com/us/book/9783540733973" target="_blank">PH5</a> 
        paths for 
        <a href="https://github.com/firepick1/FireStep/wiki" target="_blank">FireStep&trade;</a>
        motion controllers.
        Supports FirePick Delta and 
        <a href="https://github.com/firepick1/FireSlide" target="_blank">FireSlide&trade;</a> robots</dd>
    <dt><samp>/images</samp></dt>
    <dd>REST service for image storage stores images indexed by camera and location.</dd>
    <dt><samp>/firesight</samp></dt>
    <dd>REST service for 
        <a href="https://github.com/firepick1/FireSight/wiki" target="_blank">FireSight&trade;</a>
        image processing.
    </dd>
    <dt><samp>/measure</samp></dt>
    <dd>REST service for measuring precision and accuracy.
    </dd>
</dl>

<h3>Install</h3>
Currently, `firenodejs`&trade; is supported on Linux:
<ul>
<li><a href="https://github.com/firepick1/firenodejs/wiki/Raspberry-Pi">Raspberry Pi: Model B, Model B+, Pi 2 Model B</a> with Raspbian/Jessie
<li><a href="https://github.com/firepick1/firenodejs/wiki/Install">other Linux platforms</a> with Debian 
</ul>

* [Install firenodejs REST server](Install)
