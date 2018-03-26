From a base installation of OctoPi, various TFTs may have problems displaying the interface.  (This may be due, in part, to the base OctoPi install having no X components at all.)

The steps I followed to get the [Adafruit PiTFT Plus](https://www.adafruit.com/product/2441) working were:

1. Install the TFT with Adafruit's script:
```sh
> cd ~
> wget https://raw.githubusercontent.com/adafruit/Adafruit-PiTFT-Helper/master/adafruit-pitft-helper2.sh
> chmod +x adafruit-pitft-helper2.sh
> sudo ./adafruit-pitft-helper2.sh
```
    * When asked if you want the console to appear on the PiTFT display, answer "yes".
2. Install the prerequisites for OctoPrint-TFT:
```sh
> sudo apt install xserver-xorg
> sudo apt install xinit
> sudo apt install libgtk-3-0
> sudo apt install xserver-xorg-video-fbdev
```
    * (These commands can be entered individually, or as a single `apt install`.)
    * (The last item, `xserver-xorg-video-fbdev` was needed because OctoPrint does not include the required display driver.)
3. Install OctoPrint-TFT:
```sh
> wget https://github.com/mcuadros/OctoPrint-TFT/releases/download/v0.1.2/octoprint-tft_0.1.2-1.jessie_armhf.deb
> sudo dpkg -i octoprint-tft_0.1.2-1.jessie_armhf.deb
```
4. Create the X config file for the TFT:
```sh
> sudo nano /usr/share/X11/xorg.conf.d/99-pitft.conf
```
    * Paste the following contents:
```sh
Section "Device"
Identifier "PiTFT"
Driver "fbdev"
Option "fbdev" "/dev/fb1"
EndSection
```
5. Remove an old / incorrect config file:
```sh
> sudo mv /usr/share/X11/xorg.conf.d/99-fbturbo.conf ~
```
6. Change the OctoPrint-TFT service to output to framebuffer 1, rather than 0:
```sh
> sudo nano /lib/systemd/system/octoprint-tft.service
```
   and edit the command line from:
```sh
ExecStart=/usr/bin/xinit /usr/bin/OctoPrint-TFT -- :0 -nolisten tcp -nocursor
```
   to
```sh
ExecStart=/usr/bin/xinit /usr/bin/OctoPrint-TFT -- :1 -nolisten tcp -nocursor
```
7. Make sure things are linked properly:
```sh
> sudo ln -sf /lib/systemd/system/octoprint-tft.service /etc/systemd/system/display-manager.service
> systemctl set-default graphical.target
```
8. Reboot and everything should work!

The above steps should also work for the Waveshare 3.5inch RPi LCD (A) 320×480 display, just be sure to replace the Adafruit install script in the first step with the driver from the Waveshare site.