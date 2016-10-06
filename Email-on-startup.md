Fresh install:

    sudo apt-get install smtp mailutils
    sudo mkdir /var/mail/ses
    sudo chown ses: /var/mail/ses
    sudo cp bin/ssmtp.conf /etc/ssmpt

To install and start systemd startup script:

    sudo cp psm.email.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.email.service
    sudo systemctl start psm.email.service