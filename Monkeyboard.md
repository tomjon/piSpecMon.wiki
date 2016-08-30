The Monkeyboard <http://www.monkeyboard.org> provides (amongst other things) RDS capabilities.

Fresh installation: (see [here](http://www.monkeyboard.org/tutorials/78-interfacing/87-raspberry-pi-linux-dab-fm-digital-radio))

    wget http://www.monkeyboard.org/images/products/dab_fm/raspberrypi_keystone.tgz
    tar -xvzpf raspberrypi_keystone.tgz keystonecomm/
    cd keystonecomm/KeyStoneCOMM/
    sudo make install
    cd ../app/
    make
    sudo ./testdab
