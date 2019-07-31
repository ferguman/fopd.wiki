
[[Exploring .img files on Linux|https://dev.iachieved.it/iachievedit/exploring-img-files-on-linux/]]

[[Mender Convert Git| https://github.com/mendersoftware/mender-convert]]

[[Raspberry Pi Mender Convert Walkthrough | https://hub.mender.io/t/raspberry-pi-3-model-b-b-raspbian/140]]

# Create a Mendor Ready Master Image

Note: These instruction assume that you are maintaining a Raspbian image that serves as a "Golden" copy. This golden system serves as the input to the Mender Convert utility.  As such one must not leave any artifacts such as passwords on the golden copy.  All development is done on protected Mender enabled devices and then once the code is checked into Git it is downloaded to the golden copy.

- Create the desired Raspbian release and configure as per this wiki [TODO: add links]
- Install the desired version of Couchdb
   - The location of the couchdb may be set in the local.ini file.
   - The admin username/password can be set in the local.ini file. I setup the username/password: admin/fopd.
   - Put the couchdb server in single node mode, create a database named fopd, create a user named fopd with password fopd. Add the view that allows the fopd code to query the db for sensor readings.
- [[Install PlatformIO|https://github.com/ferguman/openag-firmware/wiki/Firmware-Installation]] - This page contains the information to install PlatformIO and to clone the openag-firmware code.  This adds support to fopd for flashing and testing the Openag Arduino Microcontroller code.
- Delete all but the first two lines of /etc/wpa_supplicant/wpa_supplicant.conf
- Follow the procedure to put the system in [[hotspot|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] mode.
- Create the fopd directory and clone the fopd git repository.
   - Clone fopd
   - Setup the python environment
   - Install all the python dependencies
   - Edit settings.py to set the correct values
- Create the img file
- Upload to the mender service and deploy to the remote devices as needed.
