# Setup Access Point Functionality

See [[Setting up a Raspberry Pi as an access point in a standalone network (NAT) | https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md]] for instruction on how to setup a wireless access point.

Note: The reference above uses the subnet 192.168.4.1/24. This is purely arbitrary but pick a subnet that is distinct from pre-existing networks on your LAN.

I confirmed that that the above reference works on one of the pis (fc3).  Note: that in addition to the commands in the above referenced document one must run ```sudo systemctl unmask hostapd```. 

# Switch from Access Point to Wireless Client

```sudo vim /etc/dhcpcd.conf``` - Remove the static IP assignment by deleting or commenting the following lines in the file:

```
#interface wlan0
#    static ip_address=192.168.5.1/24
#    nohook wpa_supplicant
```

```sudo systemctl disable hostapd``` - Turn off the Access Point server.

```sudo systemctl disable dnsmasq``` - Turn off the DHCP server.

```sudo reboot now``` - Reboot.  After the reboot the raspberry pi will use wlan0 as a wireless client and connect to the wireless network that you have configured in wpa_supplicant

# Switch from Wireless Client to Access Point 

```sudo vim /etc/dhcpcd.conf``` - Add the static IP assignment by adding or un-commenting the following lines in the file:

```
interface wlan0
    static ip_address=192.168.5.1/24
    nohook wpa_supplicant
```

```sudo systemctl enable dnsmasq``` - Turn on the DHCP server.

```sudo systemctl enable hostapd``` - Turn on the Access Point server.

```sudo reboot now``` - Reboot. After the reboot you will be able to access the fopd via it's WIFI hotspot.

# Simultaneous Access Point and WIFI Client

It would be nice to be able to run the 
AP and a wireless client at the same time.  

```iw list``` - Look at the chunk of output produced by this command with the heading ```valid interface combinations```. The information will indicate if your wireless radio supports operating simultaneously as both a wireless client and as an access point.

Here is a list of links that detail how to setup a system for simultanious AP and Wifi client operation. I have not been able to get this to work on the Raspberry pi:

- https://superuser.com/questions/1272705/wifi-single-radio-acting-as-ap-and-ap-client-simultaneously
- https://wiki.archlinux.org/index.php/Software_access_point#Wireless_client_and_software_AP_with_a_single_Wi-Fi_device
- https://unix.stackexchange.com/questions/401464/deciphering-the-output-of-iw-list-valid-interface-combinations
