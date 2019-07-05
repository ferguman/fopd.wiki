# Create SD Card

- Download fopd mender image
- Burn to SD Card
- Boot SD Card

# Secure the fopd Wi-Fi Network

- Look for a Wi-Fi network named ```fopd``` and connect to it using the password that came with your download.  How you do this depends on your system (e.g. Mac OS X, Windows, IOS, Android, etc).
- Change the Wi-Fi Password
   - ```ssh pi@fopd.local```
   - ```sudo vim /etc/hostapd/hostapd.conf``` - Locate the line that contains ```wpa-passphrase=...``` and change the passphrase to whatever you want it to be subject to it being a legal wifi passphrase. Then save your change and exit vim.  SAVE THE NEW PASSWORD. You will need it in order to connect to the fopd Wi-Fi network in the future.
   - ```sudo systemctl restart hostapd``` - This will restart the Wi-Fi access point and your connection to the Raspberry Pi will be lost.  At this point your system will disconnect. You will then need to reconnect to the wifi fopd network using the new password that you specified in hostapd.conf.

# Establish an Internet Connection
Decide which way you want your Raspberry to connect to the internet (Ethernet or Wi-Fi) and follow the appropriate instructions below.

## Ethernet Connection

  - Connect your device to your Ethernet network using an appropriate cable and then verify that you see the device on your network and can connect using SSH.

## Wi-Fi Network

   - 

## Select fopd Wi-Fi Mode

There are 2 modes: Auto and Manual
Note that the Wi-Fi switch turns on the Wi-Fi and switches the mode to manual.  This allows one to gain access to the Raspberry Pi via the fopd Wi-Fi when network access is lost.

### Auto Mode

### Manual Mode

# Authorize the Device on the fopd Mender OTA Update network