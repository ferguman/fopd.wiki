
[[Exploring .img files on Linux|https://dev.iachieved.it/iachievedit/exploring-img-files-on-linux/]]

[[Mender Convert Git| https://github.com/mendersoftware/mender-convert]]

[[Raspberry Pi Mender Convert Walkthrough | https://hub.mender.io/t/raspberry-pi-3-model-b-b-raspbian/140]]

# Create a Mendor Ready Master Image

- Delete all but the first two lines of /etc/wpa_supplicant/wpa_supplicant.conf
- Follow the procedure to put the system in [[hotspot|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] mode.
- Create the fopd directory and clone the fopd git repository.
   - Edit settings.py to set the correct values
