# Required stuff
* Raspberry Pi 3 Model B 
* Power supply for RPi
* SD Card (minimum 4GB)
* any display to connect to RPi
* any usb keyboard

# Preparations

## Install Raspbian Stretch Lite
1. Get [Raspbian Stretch Lite](https://www.raspberrypi.org/downloads/raspbian/)
2. Flash the unzipped xxxx-xx-xx-raspbian-stretch-lite.img to an sd card using e.g. [Etcher](https://etcher.io/)
3. Put the sd card in your RPi and power on your RPi
4. Log in (user: pi, password: raspberry)

## Set hostname
1. Start raspberry config
> sudo raspi-config
2. Choose '2. Hostname'
3. Enter 'sonofcalendar'

## Change keyboard layout
1. Start raspberry config
> sudo raspi-config
2. Choose '4 Localisation Options'
3. Choose 'I3 Change Keyboard Layout'
4. Select the desired keyboard
5. Set the desired keyboard layout (e.g. "Deutsch")
6. Reboot for changes to take place

## Set up wifi via command line
1. Change wpa_supplicant.conf
> sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
2. Add the following to the end of the file
>  network={<br>
>     ssid="testing"<br>
>     psk="testingPassword"<br>
> }
3. Reboot for changes to take place

Find further information [here.](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

## Install graphical desktop
1. Install xfce4
> sudo apt-get -y install Xfce4
2. Select '/usr/bin/Xfce4-session' as starting option
> sudo update-alternatives --config x-session-manager 
3. Reboot for changes to take place

## Disable overscan
1. Change boot config
> sudo nano /boot/config.txt
2. Change line '#disable_overscan=1' to 'disable_overscan=1'
3. Save file
4. Reboot for changes to take place

## Rotate display
1. Change boot config
> sudo nano /boot/config.txt
2. Add line 'rotate_display=1'
3. Save file
4. Reboot for changes to take place

## Rotate touch
1. Install xinput
> sudo apt-get install xinput
2. Create a file /home/pi/.config/autostart/sonofcalendar.desktop with the following content:
> [Desktop Entry]<br>
> Type=Application<br>
> Name=sonofcalendar<br>
> Exec=/home/pi/sonofcalendar.sh<br>
3. Create a file /home/pi/sonofcalendar.sh with the following content:
> #! /bin/sh<br>
> xinput --set-prop 'Advanced Silicon S.A. CoolTouch(TM) System' 'Coordinate Transformation Matrix' 0 1 0 -1 0 1 0 0 1
4. Reboot for changes to take place 

## Auto login
1. Start raspberry config
> sudo raspi-config
2. Choose '3 Boot Options'
3. Choose 'B4 Desktop Autologin'
4. Reboot for changes to take place

## Install SSH
1. Start raspberry config
> sudo raspi-config
2. Choose '5 Interfacing options'
3. Choose 'P2 SSH'
4. Select 'Yes'
5. Reboot for changes to take place

## Install chromium
1. Install chromium
> sudo apt-get -y install chromium-browser

## Autostart chromium with certain website in kiosk mode
1. Change sonofcalendar.sh startup script
> sudo nano /home/pi/sonofcalendar.sh
2. Add the following line to the end of the file
> /usr/bin/chromium-browser --noerrdialogs --disable-session-crashed-bubble --disable-infobars --kiosk http://www.website.com
3. Reboot for changes to take place

## install java 
> sudo apt-get update && sudo apt-get install oracle-java8-jdk

## Dateifreigabe einrichten (zum Übertragen der sonofcalendar-x.x.jar)
1. Samba installieren
> sudo apt-get install samba samba-common
2. Verzeichnis für Freigabe anlegen
> mkdir /home/pi/sonofcalendar
3. Freigabe in Konfiguration eintragen
> sudo /etc/samba/smb.conf

> [SonOfCalendar]<br>
> comment = share for sonofcalendar.jar<br>
> path = /home/pi/sonofcalendar<br>
> read only = No<br>
4. Add SMB user pi (password= raspberry):
> sudo smbpasswd -a pi
5. Dienste neu starten
> sudo service smbd restart<br>
> sudo service nmbd restart
