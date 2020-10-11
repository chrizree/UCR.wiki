# Welcome to the UCR wiki!

## Background
This is a project that converts an ordinary USB wall charger into also providing a OpenWRT based router that uses the USB charger as its power source.

## Software preparation of the Omega
Even though Onion has done a good job in making the Omega2 line available and user friendly, its OnionOS has some shortcomings and one of them is an outdated operating system that gives problems when trying to install additional packages. Most often related to incompatible kernel versions and such.

So... in order to catch up with the development of OpenWRT, it's advisable to use a newer version, so why don't go with the official OpenWRT distribution since the Onion Omega2+ is supported!
[https://openwrt.org/toh/hwdata/onion/onion_omega2plus](https://openwrt.org/toh/hwdata/onion/onion_omega2plus)

The Omega2 is also supported, btw
https://openwrt.org/toh/hwdata/onion/onion_omega2

So, here it comes... **YOU ARE DOING THIS ON YOUR OWN RISK!** :-) It might brick your precious Omega2+, I have spoken...

You will need:
- a PC capable of running a serial console (such as "screen" for Linux)
- an Onion Omega2+ (an Onion Omega2 will work as well, but not verified by me)
- an Omega2 dock of some kind that offers a USB port with serial/UART capabilities such as the Expansion Dock or the Mini Dock. NOTE! The Power Dock, Power Dock 2 and Arduino Dock 2 does NOT offer a USB-to-Serial chip
- a USB cable (Micro USB to Type A USB)
- a USB flash drive with at least 10 MB of storage (the OpenWRT firmware bin file isn't larger than about 4+ MB)


Start off by downloading the OpenWRT firmware image file from the OpenWRT web site. It's the "Firmware OpenWrt Upgrade URL" that is relevant, not the "Firmware OpenWrt snapshot Upgrade URL".

For example:
https://downloads.openwrt.org/releases/19.07.4/targets/ramips/mt76x8/openwrt-19.07.4-ramips-mt76x8-omega2p-squashfs-sysupgrade.bin

Also grab the checksum by removing the filename from the URL above and visit the checksums page:
https://downloads.openwrt.org/releases/19.07.4/targets/ramips/mt76x8/

The names are shortened, so "openwrt-19.07.4-ramips-mt76x8-omega2p-squashfs-sysupgrade.bin" is represented by "omega2p-squashfs-sysupgrade.bin" in the list of checksum hashes.

Verify the checksum of the downloaded bin file against the checksum available on the OpenWRT web site

Put the firmware bin file on a FAT32 formatted USB flash drive

Insert the Omega into the dock

Insert the USB flash drive with the firmware bin file into the Type A USB port of the Omega2 dock

Connect the Omega to the PC with the USB cable and power it on (if the dock power switch next to the Micro USB port is in its ON position, the Onion will boot automatically)

Create a serial connection from the PC to the Omega (the device name might differ), you should be greeted with the OnionOS banner and a prompt. You might need to press the enter key on your PC keyboard in order to get to the command line prompt.

screen /dev/ttyUSB0 115200
(sudo might be needed if you aren't root)

The USB flash drive should automount at boot, run df -h to check that it is available, most likely as /dev/sda1 and mounted at /mnt/sda1

Run ls /mnt/sda1 to verify that the firmware bin file is available

Verify the sha256 checksum of the bin firmware file once again to really be sure that the file hasn't gotten corrupt during the copy operation

Now it's time to upgrade the Omega, run the following command at the Omega prompt

sysupgrade -n /mnt/sda1/openwrt-19.07.4-ramips-mt76x8-omega2p-squashfs-sysupgrade.bin

The option/parameter "-n" does not save configuration over reflash so that we get a fresh installation of OpenWrt

The flashing procedure starts and will take approximately 1 minute to finish (LED will flash when upgrading). The Omega will reboot when done. Since the serial connection will be kept alive, you will be able to see the reboot sequence. Again, if you don't get any command prompt, just hit enter to force it and you will see the following:

_BusyBox v1.30.1 () built-in shell (ash)_

_(ASCII art removed...)_

 _OpenWrt 19.07.4, r11208-ce6496d796_

_WARNING! =====================================_
_There is no root password defined on this device!_
_Use the "passwd" command to set up a new password_
_in order to prevent unauthorized SSH logins._


So, let's first obey our new "vanilla OpenWRT friend" and change the root password using passwd

"Vanilla" OpenWRT does not have any WiFi interfaces up and running per default, so this needs to be taken care of, execute:

uci set wireless.radio0.disabled=0

uci commit

wifi


Now run ifconfig and verify that a wlan0 wireless interface has been enabled

Check the "air" from a PC (or any WiFi capable device) for an access point named "OpenWrt"

Connect to the access point (no psk, it's in "open" mode) and you will get an IP address from the 192.168.1.0/24 range

Open a browser and head over to 192.168.1.1 to access the OpenWRT LuCI web GUI interface

Log in with the same credentials as you set using the passwd command at the Omega serial command prompt

Go to "Network" > "Wireless" and select to edit the line representing the "OpenWrt" SSID/AP

Here you may change the ESSID name and the channel it operates on along with AP security (and anything else of choice)

First change the ESSID ("MgmtAP" or such, it's your choice) and set the country

When done, hit "Save" and then "Save & Apply"

Since the ESSID is changed, the PC will disconnect from the AP, reconnect again using the new ESSID

Go back and set the wireless security plus a PSK (WPA2-PSK/AES-CCMP)

Hit "Save" and then "Save & Apply"

OK, so now there is an AP configured with reasonable security in place

Now let's connect the Omega to the internet using a wireless network that we know the credentials for, in the same menu ("Network" > "Wireless"), select the row with "radio0" and click "Scan", then click "Join Network" on the line/row representing the WLAN that you want to connect the Omega to, then click "Save" and "Save & Apply"

Since the default IP address range used is pretty common, it might be a good idea to configure some other IP range (private non routable) for the internal network of the Omega (such as 10.16.32.1). This can be done in "Network" > "Interfaces", click "Edit" on the row representing the "LAN" interface. Under the tab "General settings" the IP range can be set in the textbox "IPv4 address". Click "Save" and "Save & Apply". Reconnect to the AP to get a new IP address from the new IP address range.

At this point it's more or less "rock'n roll" since we have an access point set up and also access to a network as a "client".

Even though it's to less use if someone really wants to find the AP, the AP can still be configured to be hidden.

It is also perhaps a good thing to change the hostname of the Omega since it will show up in the DHCP leases as "OpenWrt" in the network that it is connected to. It could be a good thing to not reveal to others on the network that it is a device running OpenWRT, so give the Omega a name like "testpc09" or such, this is configured under "System" > "System". Also change the timezone in this sub menu.

That's about it when it comes to operating system and settings. It's of course possible to tweak even further, but that's not mandatory for this project.

## Hardware preparations

Now let's head over to the hardware stuff...

The first thing is to find a USB charger that can fit the Omega inside its original casing. In addition to that it should be easy to open the case without damaging it too much, i.e. if screws are used, then it's an advantage for sure. It's especially an advantage when using the Omega2+ and wanting to get easy access to the SD card attached to the Omega. The charger pictured below was used for this project.

![01](https://user-images.githubusercontent.com/67806507/95686385-c7b39a80-0bfd-11eb-9e2d-4f812bedc69f.JPG)

This particular charger has two USB ports. Not mandatory at all, but a nice feature.

![02](https://user-images.githubusercontent.com/67806507/95686417-05182800-0bfe-11eb-95cd-d0ddb10096a6.JPG)

When the charger has been opened, it looks like this. The headers for the USB ports are highlighted in red.

![03](https://user-images.githubusercontent.com/67806507/95686419-077a8200-0bfe-11eb-896e-a289ab73a17d.JPG)

Make sure that the Omega fits inside the lid of the charger. No problems here.

![04](https://user-images.githubusercontent.com/67806507/95686420-09dcdc00-0bfe-11eb-8c0c-21397128c035.JPG)

Now it's time to locate the pins for ground and 5 volts on the USB header. On each four pin header row, the ground pin is the leftmost pin of the four and the 5V is the rightmost. Use a multimeter to make sure the pins are correctly located.

![05](https://user-images.githubusercontent.com/67806507/95686423-0c3f3600-0bfe-11eb-9896-585d9658ecc4.JPG)

Now it's time to make the Omega a bit "smaller" by removing the pins/headers since they are not needed and just take up space.

![06](https://user-images.githubusercontent.com/67806507/95686426-0f3a2680-0bfe-11eb-9a48-1b9d9d4011c5.JPG)

Rather than trying to remove the header as a unit, it's easier to remove the plastics that supports the header pins and then use a solder iron and some pliers to remove them one by one.

![07](https://user-images.githubusercontent.com/67806507/95686427-1103ea00-0bfe-11eb-9c68-c5a2bc294295.JPG)

Since the Omega runs on 3.3 volts, the 5 volts that the USB charger supplies has to be stepped down to 3.3 volts. This can easily be done by using a 3.3V voltage regulator, most often named LD1117, LD1117V33 or just LD33V. Some recommend using at least a 10µF capacitor on the input and output for stability. The original regulator looks like the one at the bottom of the image below, for this project it was cut to take less space.

![08](https://user-images.githubusercontent.com/67806507/95686455-3db80180-0bfe-11eb-94c4-9d816ccfc0bd.JPG)

The image below shows the regulator with soldered wires. The pinout for the regulator is easy to find. Onion has information on their web page about powering the Omega without any dock.
https://docs.onion.io/omega2-docs/hardware-prep-no-dock.html#hardware-prep-no-dock

![09](https://user-images.githubusercontent.com/67806507/95686458-3f81c500-0bfe-11eb-8d73-a5fe8b3b5fd5.JPG)

Next step is to glue the regulator to the inside of the charger case.

![10](https://user-images.githubusercontent.com/67806507/95686460-414b8880-0bfe-11eb-8bda-a57a2a7f831b.JPG)

Now solder the red wire that goes to the Vin of the regulator and the black wire that goes to the Gnd pin of the regulator. Put some glue on the wires to avoid unnecessary strain on the solder points.

![11](https://user-images.githubusercontent.com/67806507/95686463-43ade280-0bfe-11eb-9063-fea09c2ecc7c.JPG)

The next picture shows when the two other wires has been soldered to 3.3V in and Gnd on the Omega. See the link above to the Onion web site for information about pin assignment of the Omega. Also put some shrink tube over the Omega to not get any short circuit. Make sure it's possible to access the SD card slot on the Omega though.

![12](https://user-images.githubusercontent.com/67806507/95686468-4577a600-0bfe-11eb-92f6-5e16c0354aee.JPG)

So, it's time to put the case together and see if the thing flies. No problems here...

![13](https://user-images.githubusercontent.com/67806507/95686472-47416980-0bfe-11eb-8fed-f94310764e9d.JPG)

Connecting to the AP of the Omega equipped USB charger from an Android phone.

![14](https://user-images.githubusercontent.com/67806507/95686475-490b2d00-0bfe-11eb-93cf-ade4c6c1fa22.png)

Also accessing the OpenWRT LuCI web interface from the phone. Just to verify it all.

![15](https://user-images.githubusercontent.com/67806507/95686476-4b6d8700-0bfe-11eb-8c99-bdaf73d6f8e0.png)


OK, so that's all folks! Now it's just playtime ahead using all the tools and functionality that OpenWRT can give you :-)
