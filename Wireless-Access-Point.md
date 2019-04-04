# Setup Access Point Functionality

See [[Setting up a Raspberry Pi as an access point in a standalone network (NAT) | https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md]] for instruction on how to setup a wireless access point.

I confirmed that that the above reference works on one of the pis (fc3).  Now i need to figure out how to run the 
AP and a wireless client at the same time.  See the bottom fo this link for a possible solution: https://www.raspberrypi.org/forums/viewtopic.php?t=138730

# Switch from Access Point to Wireless Client

```sudo vim /etc/dhcpcd.conf``` - Remove the static IP assignment by deleteing or commenting the following lines in the file:

```#interface wlan0
#    static ip_address=192.168.5.1/24
#    nohook wpa_supplicant
```

```sudo systemctl disable hostapd``` - Turn off the Access Point server.

```sudo systemctl disable dnsmasq``` - Turn off the DHCP server.

```sudo reboot now``` - Reboot.  After the reboot the raspberry pi will use wlan0 as a wireless client and connect to the wireless network that you have configured in wpa_supplicant

# Switch from Wireless Client to Access Point 

```sudo vim /etc/dhcpcd.conf``` - Add the static IP assignment by adding or un-commenting the following lines in the file:

```interface wlan0
    static ip_address=192.168.5.1/24
    nohook wpa_supplicant
```

```sudo systemctl enable dnsmasq``` - Turn on the DHCP server.

```sudo systemctl enable hostapd``` - Turn on the Access Point server.

```sudo reboot now``` - Reboot. After the reboot you will be able to access the fopd via it's WIFI hotspot.

TODO: Create a python component (a fopd resource) that will set up the AP automatically.  It will do this when a new system boots and when the user presses the system reset button.  Once the AP is setup the resource will turn off the dnsmasq and hostapd services and remove the entries from /etc/dhcpcd.conf and reboot to enable the wifi client to operate.

