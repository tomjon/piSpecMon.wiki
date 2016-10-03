Creation of /dev/dsp1 on startup:

    sudo modprobe snd_pcm_oss

is automated by the psm.modprobe.service systemd startup script, which should be installed by:

    sudo cp psm.modprobe.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.modprobe.service
    sudo systemctl start psm.modprobe.service

Fresh installation of audio packages:

    sudo pip install pydub
    sudo apt-get install libav-tools

To install converter as a service:

    sudo cp psm.wav2mp3.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.wav2mp3.service
    sudo systemctl start psm.wav2mp3.service