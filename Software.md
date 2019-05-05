# Software

Installation Raspberry Pi
==========================

Download Raspbian Lite Version nach /tmp und Installation mit dd
https://www.raspberrypi.org/documentation/installation/installing-images/

Booten des Raspberry Pi mit Monitor und Tastatur, User: pi, Passwort raspberry (englisches Tastaturlayout beachten)

Change locale settings und wifi configs, autologin to console, enable SSH

note IP-Address after reboot for remote login

make upgarde
# sudo apt-get update && sudo apt-get dist-upgrade
## install git
# sudo apt-get install git
## checkout git
git clone https://github.com/KaiGaertner/hackademy.git
## change branch
# git checkout reactive
## install dependencies
# sh install.sh

## https://davidjmurray.org/pico-tts-engine-on-raspberry-pi/
## install picoTTS
# sudo nano /etc/apt/sources.list
## uncomment the deb-src entry
# sudo apt-get update
# sudo apt-get install fakeroot
# sudo apt-get build-dep libttspico-utils
# cd
# mkdir pico_build
# cd pico_build
# apt-get source libttspico-utils
# cd svox-[VERSION]
# dpkg-buildpackage -rfakeroot -us -uc
# cd ..
# sudo dpkg -i *.deb

### install the audio shield
# sudo wget -O mic mic.raspiaudio.com
# sudo bash mic
## reboot with yes