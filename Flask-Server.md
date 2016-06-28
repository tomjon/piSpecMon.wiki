The Flask Server runs under Apache 2 to serve the [[Web API]].

To install on the Raspberry Pi, first install [[Apache 2]], then:

* `sudo cp bin/psm.conf /etc/apache2/sites-available`
* `sudo a2dissite 000-default`
* `sudo a2ensite psm`
* `sudo service apache2 restart`
