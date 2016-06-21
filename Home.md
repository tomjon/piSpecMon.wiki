Welcome to the piSpecMon software wiki!

The software falls broadly into the following components:

* Hamlib
* Worker - Python process that uses Hamlib to communicate with the rig and perform spectrum sweeps
* Flask Server - Python module that provides a web API for controlling the worker and storing data
* Elasticsearch
* Apache2
