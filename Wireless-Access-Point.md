See [[Setting up a Raspberry Pi as an access point in a standalone network (NAT) | https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md]] for instruction on how to setup a wireless access point.

I confirmed that that the above reference works on one of the pis (fc3).  Now i need to figure out how to run the 
AP and a wireless client at the same time.  See the bottom fo this link for a possible solution: https://www.raspberrypi.org/forums/viewtopic.php?t=138730

TODO: Create a python component (a fopd resource) that will set up the AP automatically.  It will do this when a new system boots and when the user presses the system reset button.  Once the AP is setup the resource will turn off the dnsmasq and hostapd services and remove the entries from /etc/dhcpcd.conf and reboot to enable the wifi client to operate.

