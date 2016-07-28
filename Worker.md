The worker is a process on the [[Raspberry Pi]] that uses Hamlib to collect spectrum data from the [[Rig]]. It posts the data to [[Elasticsearch]]. The [[Flask Server]] communicates with the worker using the Linux signal `SIGUSR1` and the files `.config` and `.monitor`, whilst the file `.pid` contains the current worker PID.

Worker prerequisites:

    sudo apt-get install python-dev
    sudo pip install RPi.GPIO

The worker is installed as a systemd service:

    sudo cp psm.worker.service /lib/systemd/system
    sudo systemctl daemon-reload
    sudo systemctl enable psm.worker.service

To start/stop service:

    sudo systemctl start psm.worker.service
    sudo systemctl stop psm.worker.service
    sudo systemctl restart psm.worker.service
