Welcome to the Pi_wx_station wiki!

sudo apt install vim
sudo apt install vim-gtk -> can copy and paste between two vi windows using "+y "+p

https://raspberrypi.stackexchange.com/questions/57887/disable-sudo-for-user-pi-or-require-root-password
Remove "NO" from "NOPASSWORD" in /etc/sudoers.d/010_pi-nopasswd to require password for sudo commands

https://projects.raspberrypi.org/en/projects/build-your-own-weather-station/1
git clone https://github.com/RaspberryPiFoundation/weather-station
sudo pip3 install RPi.bme280

https://learn.adafruit.com/adafruit-bme280-humidity-barometric-pressure-temperature-sensor-breakout?view=all
sudo pip3 install adafruit-circuitpython-bme280

https://learn.adafruit.com/circuitpython-on-raspberrypi-linux/installing-circuitpython-on-raspberry-pi
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install python3-pip
sudo pip3 install --upgrade setuptools
cd ~
sudo pip3 install --upgrade adafruit-python-shell
wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/raspi-blinka.py
sudo python3 raspi-blinka.py -> y to reboot
sudo python3 raspi-blinka.py -> run 2nd time
ls /dev/i2c* /dev/spi* -> should see three files running this code

Crontab ****DO NOT COPY AND PASTE FROM THIS DOC TO CRONTAB!!!**** Also, make sure the script for measurement cycle ends before the following one begins - causes rainfall not to be recorded
crontab -e ->use vim.basic
*/15 * * * * sudo python3 SCRIPT.py #runs python script every 15 min
0 0 * * * > /var/mail/pi #only keeps the last 100 lines of mail file. Will run daily at 12 AM