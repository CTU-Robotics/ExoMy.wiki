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
* Connect mouse, keyboard, monitor
* Set it up (username, password, wifi)
* Open this repository on RPI
* Download the code
* Open terminal by: Ctrl + Alt + T
* Paste into terminal by Ctrl + Alt + V
* Download dependencies:
```bash
sudo apt-get update
sudo apt-get install -y python3-pip python3-smbus python3-dev p7zip-full
sudo apt updatehostname -I
sudo apt install python3-picamera2 python3-opencv python3-flask
hostname -I
```
* Enable I2C communication
```bash
sudo raspi-config nonint do_i2c 0
```
* Interface options -> I2C -> Enable
* Verify everything:
```bash
whoami
ls -l /home/exomy/Downloads/exomy.py
file /usr/bin/python3
```
* Expected: user: exomy; file exists; python → python3.13hostname -I
* Run the script manually:
```bash
cd /home/exomy/Downloads
/usr/bin/python3 exomy.py
```
* Do the calibration of drive motors
* Add permissions (gamepad + I²C)
```bash
sudo usermod -aG input,i2c exomy
```
* Create the systemd service (auto start):
```bash
sudo nano /etc/systemd/system/exomy.service
```
* Paste this exact service unit:
```bash
[Unit]
Description=ExoMy Rover Control (Camera + Gamepad + I2C)
After=network-online.target systemd-udevd.service multi-user.target
Wants=network-online.target

[Service]
Type=simple
User=exomy
WorkingDirectory=/home/exomy/Downloads
ExecStart=/usr/bin/python3 /home/exomy/Downloads/exomy.py
Restart=always
RestartSec=2
Environment=PYTHONUNBUFFERED=1
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```
* Save & exit nano:

* Inside nano: CTRL + O (save)-> ENTER -> CTRL + X (exit)
* Reload systemd:
```bash
sudo systemctl daemon-reload
```
* Enable at boot:
```bash
sudo systemctl enable exomy.service
```
* Start it now:
```bash
sudo systemctl start exomy.service
```
* Check status:
```bash
sudo systemctl status exomy.service
```
* View live logs:
```bash
journalctl -u exomy.service -f
```
* Reboot test:
```bash
sudo reboot
```
* After boot, check:
```bash
journalctl -u exomy.service --since "5 minutes ago"
```
* Find IP of the rpi by:
```bash
hostname -I
```
* type into web browser (connect to the same network): <raspberrypi_ip>:8080
* Now you should see live video feed and you should be able to controll exomy with the gamepad