PiSpecMon - Raspberry Pi Spectrum Monitor

![conceptual diagram](https://raw.githubusercontent.com/jennyb/piSpecMon/master/doc/psm.png)

The project consists of the following main components:

* [[PSM Unit]] - physical box containing the rig, Raspberry Pi and supporting hardware
* [[Rig]] - radio rig (AOR AR8200)
* [[Raspberry Pi]] - a Pi3 device with software for driving the rig and storage for collected data
* [[USB Audio Device]] - a USB audio device for recording audio from the radio rig
* [[Browser]] - users use a web browser to drive spectrum scans and view data
* [[Apache2]] - web server software on the Pi
* [[Elasticsearch]] - data store software on the Pi

The software components contained in this github repository:

* [[Worker]] - uses [[Hamlib]] to communicate with the rig and perform spectrum sweeps, storing data in Elasticsearch
* [[Flask Server]] - provides a web API for controlling the worker and storing data
* [[Audio samples]]

The software and dependencies are distributed via a disk image, but in the absence of an image, some components need specific installation on a 'fresh' Raspberry Pi - see [[Fresh Installation]].