The Hamlib C library, with Python bindings, is used to communicate via the Pi's serial port with the [[Rig]].

To install on a fresh Pi:

    sudo apt-get install python-dev autoconf libtool swig texinfo
    git clone https://github.com/N0NB/hamlib
    cd hamlib
    git apply ../hamlib-python-bindings.patch
    cd ..
    mkdir hamlib-build; cd hamlib-build
    sh ../hamlib/autogen.sh CFLAGS="-g -O0" --with-python-binding --without-cxx-binding
    make
    sudo make install
    sudo ldconfig

Generate patch:

    hamlib> git diff origin/master tjwinch > ../piSpecMon/psm.patch