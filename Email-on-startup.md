Fresh install:

    sudo apt-get install ssmtp mailutils bsd-mailx
    sudo cp bin/ssmtp.conf /etc/ssmtp

To install and start systemd startup script:

    sudo cp psm.email.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.email.service
    sudo systemctl start psm.email.service