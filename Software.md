* download raspberry pi imager
* insert SD card to computer
* choose device: Raspberry Pi 5
* choose operating system: Raspberry Pi OS (64-bit)
* choose storage: SD card
* press next
* Would you like to apply OS customisation  settings?: NO
* Are you sure you want to continue?: YES
* When the write finishes, remove SD card
* Insert SD card to RPI
* Connect mouse, keyboard, monitor and power supply (ordinary C?)
* Set it up (username, password, wifi)
* Open this repository on RPI
* Download the code
* sudo apt-get update
* sudo apt-get install -y python3-pip python3-smbus python3-dev p7zip-full
* sudo apt updatehostname -I
* sudo apt install python3-picamera2 python3-opencv python3-flask
* hostname -I
* run the camera script
* type into web browser (connect to the same network): <raspberrypi_ip>:8080
* sudo apt update && sudo apt install -y python3 python3-smbus python3-evdev && sudo raspi-config nonint do_i2c 0
* Interface options -> I2C -> Enable
* Run the main script
* Do the calibration
* Do the auto start:
* sudo nano /etc/systemd/system/exomy-camera.service

* [Unit]
* Description=ExoMy camera stream + joystick + I2C servos
* After=network-online.target systemd-udevd.service multi-user.target
* Wants=network-online.target

* [Service]
* Type=simple
* User=exomy
* WorkingDirectory=/home/exomy/ExoMy-master
* # Use system Python; if you use a venv, replace with /home/exomy/venv/bin/python
* ExecStart=/usr/bin/python3 /home/exomy/ExoMy-master/camera_stream.py
* Restart=always
* RestartSec=2
* Environment=PYTHONUNBUFFERED=1
* StandardOutput=journal
* StandardError=journal

* [Install]
* WantedBy=multi-user.target


* sudo systemctl daemon-reload
* sudo systemctl enable exomy-camera.service
* sudo systemctl start exomy-camera.service

* sudo systemctl status exomy-camera.service
* journalctl -u exomy-camera.service -f

```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-smbus python3-dev p7zip-full
sudo apt updatehostname -I
sudo apt install python3-picamera2 python3-opencv python3-flask
hostname -I