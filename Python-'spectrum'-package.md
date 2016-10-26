The python `.py` files in the `spectrum` directory should be installed as a Python package:

    piSpecMon$ sudo -H pip install -e .

Unit tests can then be executed by:

    piSpecMon/spectrum$ pytest test/*

Python source can be checked for niceness using `pylint`:

    piSpecMon/spectrum$ pylint *.py

Note that the package must be installed to run the scripts, but this is done by the `./deploy.sh` script.