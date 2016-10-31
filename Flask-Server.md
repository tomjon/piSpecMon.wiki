The Flask Server runs under Apache2 to serve the [[Web API]].

To install on the Raspberry Pi, first install [[Apache2]], then:

    sudo pip install flask flask-login
    sudo apt-get install libapache2-mod-wsgi
    sudo cp bin/psm.server.conf /etc/apache2/sites-available
    sudo a2dissite 000-default
    sudo a2ensite psm.server
    sudo service apache2 restart

It is possible for data corruption to occur on the Pi's SD card resulting in unimportable Python modules (corrupted .pyc files). To fix:

    sudo find / -name '*.pyc' -delete

To create the first admin user(s):

    spectrum $ python users.py <username> <password>

## Build tools

    curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
    sudo apt-get install nodejs
    npm install
    static $ npm run tsc

If errors are encountered the following may be required:

    sudo npm install typings --global