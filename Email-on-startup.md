Fresh install:

    sudo apt-get install exim4-config mutt
    sudo dpkg-reconfigure exim4-config

The latter will ask configuration questions - mostly the answers are the defaults - first question middle answer, and the hostname should be ofcom.net (not PSMxx).

To install and start systemd startup script:

    sudo cp psm.email.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.email.service
    sudo systemctl start psm.email.service