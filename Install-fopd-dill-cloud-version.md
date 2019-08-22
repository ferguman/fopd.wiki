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
In this step you will switch your fopd from being a hotspot to being a Wi-Fi client.  Note that if your fopd has an Ethernet port the you can simple connect to your network via this port and turn off the hotspot.
 
   - Follow the instructions at [[Switch from Access Point to Wireless Client|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] in order to turn off your hotspot and enable the Wi-Fi client.

      - ```sudo systemctl restart hostapd``` - This will restart the Wi-Fi access point and your connection to the Raspberry Pi will be lost.  At this point your system will disconnect. You will then need to reconnect to the wifi fopd network using the new password that you specified in hostapd.conf.

## TODO: Select fopd Wi-Fi Mode

There are 2 modes: Auto and Manual
Note that the Wi-Fi switch turns on the Wi-Fi and switches the mode to manual.  This allows one to gain access to the Raspberry Pi via the fopd Wi-Fi when network access is lost.

### Auto Mode

### Manual Mode

# Join fopd cloud