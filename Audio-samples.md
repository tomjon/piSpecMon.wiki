Create /dev/dsp1 on startup (needs automating):

    sudo mod probe snd_pcm_oss

Fresh installation of audio packages:

    sudo pip install pydub
    sudo apt-get install libav-tools

To install converter as a service:

    sudo cp psm.wav2mp3.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.wav2mp3.service
    sudo systemctl start psm.wav2mp3.service