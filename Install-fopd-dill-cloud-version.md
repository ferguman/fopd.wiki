# Create SD Card

- Download fopd mender image
- Burn to SD Card
- Boot SD Card

# Access the fopd hotspot

- Look for a Wi-Fi network named ```fopd``` and connect to it using the password that came with your download.  How you do this depends on your system (e.g. Mac OS X, Windows, IOS, Android, etc).

- ```ssh pi@fopd.local``` - The default password for pi is ```raspberry```

# Setup symbolic links for Linux files

TODO: The link setup part can be made part of the mender image build and thus would not be something the user needs to do.

- Move hostname specific files to the boot partition

   - ```sudo mkdir /boot/etc```   
   - ```sudo cp /etc/hosts /boot/etc/```
   - ```sudo mv /etc/hosts /etc/hosts.original```
   - ```sudo ln -s /boot/etc/hosts /etc/hosts```
   - ```sudo cp /etc/hostname /boot/etc/hostname```
   - ```sudo mv /etc/hostname /etc/hostname.original```
   - ```sudo ln -s /boot/etc/hostname /etc/hostname```

- Move hotspot specific files to the boot partition

   - ```sudo cp /etc/dhcpcd.conf /boot/etc/```
   - ```sudo mv /etc/dhcpcd.conf /etc/dhcpcd.conf.original```
   - ```sudo ln -s /boot/etc/dhcpcd.conf /etc/dhcpcd.conf```
   - ```sudo mkdir /boot/etc/hostapd/```
   - ```sudo cp /etc/hostapd/hostapd.conf /boot/etc/hostapd/```
   - ```sudo mv /etc/hostapd/hostapd.conf /etc/hostapd/hostapd.conf.orginal```
   - ```sudo ln -s /boot/etc/hostapd/hostapd.conf /etc/hostapd/hostapd.conf```

- Move Wi-Fi Client file to boot partition
   - ```sudo mkdir /boot/etc/wpa_supplicant```
   - ```sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /boot/etc/wpa_supplicant/wpa_supplicant.con```
   - ```sudo mv /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf.original```
   - ```sudo ln -s /boot/etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf```

# Lock pi Account
In this step we will setup the fopd to allow you to authenticate via ssh and then we will lock the pi account.  Be careful when you do these steps. If you don't have the ssh file setup correctly then you will be locked out after you lock the pi account.  Test ssh access before you close the shell used to perform the following steps.
   - ```sudo mkdir /boot/home/pi/.ssh```
   - ```sudo vim /boot/home/pi/.ssh/authorized_keys``` - Add your public key to this file.
   - ```sudo mkdir /home/pi/.ssh```
   - ```sudo ln -s /boot/home/pi/.ssh/authorized_keys /home/pi/.ssh/authorized_keys```
   - ```sudo passwd -l pi```

# Initial Configuration

   In this step you will change values such as host name and the pi password to be values personal to your fopd.  These values are maintained by Linux. 

   - Change hostname
      - ```cd /etc```
      - ```sudo vim hosts``` - change fopd to your chosen device name.
      - ```sudo vim hostname``` - change fopd to your chosen device name.

   - Change hotspot ssid and password
      - ```sudo vim /etc/hostapd/hostapd.conf``` 
      - Locate the line that contains ```wpa-passphrase=...``` and change the passphrase to whatever you want it to be subject to it being a legal wifi passphrase. Then save your change and exit vim.  SAVE THE NEW PASSWORD. You will need it in order to connect to the fopd Wi-Fi network in the future.
      - Locate the line that contains ```ssid=...``` and change the ssid value to whatever you want.

# Join your Wi-Fi network
In this step you will switch your fopd from being a hotspot to being a Wi-Fi client.  
   - Follow the instructions at [[Switch from Access Point to Wireless Client|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]].

      - ```sudo systemctl restart hostapd``` - This will restart the Wi-Fi access point and your connection to the Raspberry Pi will be lost.  At this point your system will disconnect. You will then need to reconnect to the wifi fopd network using the new password that you specified in hostapd.conf.

# Establish an Internet Connection
Decide which way you want your Raspberry to connect to the internet (Ethernet or Wi-Fi) and follow the appropriate instructions below.

## Ethernet Connection

  - Connect your device to your Ethernet network using an appropriate cable and then verify that you see the device on your network and can connect using SSH.

## Wi-Fi Network

### Configure for your Wi-Fi Network

   - ```sudo vim /etc/wpa_supplicant/wpa_supplicant.conf``` - Edit the ```wpa_supplicant.conf`` file and add the   information for your Wi-Fi network.  A sample file is copied below.  Note that you will have to set your country, ssid, and psk to values that match your network.  The sample file contains a hashed psk.  Google wpa_supplicant to learn more about how to edit this file and hashed psk values.  You could put your wifi password directly in this file but it is not recommended as this practice causes your password to be made vulnerable at multiple spots (e.g. on the SD card, in your editor's backup logs, etc).

   - I don't believe the Raspberry Pi's (i.e Model 3) currently support 5 G radios.  I tested with 2.4 G and things worked. I tested with 5 G and this stuff did not work.
   - You can enter the psk into the wpa_supplicant.conf file as plain text (e.g. psk="your password goes here") or as a hashed value (e.g. psk=1233214123412341241241231241241234123423423423423423423423423423).  On Linux use the ```wpa_passphrase``` command to generate your hashed psk value. The syntax is ```wpa_passphrase 'ssid value' pass_phrase_value```. 

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
    ssid="the Munster Household"
    psk=1233214123412341241241231241241234123423423423423423423423423423
    key_mgmt=WPA-PSK
}
```

### Turn off the fopd Wi-Fi Hotspot

   [[https://github.com/ferguman/fopd/wiki/Wireless-Access-Point#switch-from-access-point-to-wireless-client]]

## Select fopd Wi-Fi Mode

There are 2 modes: Auto and Manual
Note that the Wi-Fi switch turns on the Wi-Fi and switches the mode to manual.  This allows one to gain access to the Raspberry Pi via the fopd Wi-Fi when network access is lost.

### Auto Mode

### Manual Mode

# Join fopd cloud