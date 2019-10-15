# Introduction

This page contains information on creating Mender images using a Raspbian system as the input.  [[Mender|https://mender.io/]] is an open source OTA ecosystem.  It's current homepage has this tagline -> _Enable over-the-air software updates with the only open source client-server update manager_

Mender has many good features which I won't list here. Here are some limitations that I perceive:

   - Raspbian compatibility is limited by the fact that the Raspbian community changes its firmware drivers occasionally.  Mender cannot deploy boot partition updates so when this happens the user must re-install their entire system with a new Mender image.

   - Mender updates are full images which requires a lot of bandwidth for updates. Updates can be done manually or remotely which may alleviate this somewhat.  This is not necessarily a limitation however there are different approaches to OTA see [[this pdf|https://elinux.org/images/3/31/Comparison_of_Linux_Software_Update_Technologies.pdf]] for some alternatives. 

   - If you are only running one or a handful of fopd devices then you can certainly manage the updates manually without recourse to a system such as Mender.
 
# References
[[Exploring .img files on Linux|https://dev.iachieved.it/iachievedit/exploring-img-files-on-linux/]]

[[Mender Convert Git| https://github.com/mendersoftware/mender-convert]]

[[Raspberry Pi Model 3 Mender Convert Walkthrough | https://hub.mender.io/t/raspberry-pi-3-model-b-b-raspbian/140]]

[[Raspberry Pi Zero W Mender Convert | https://hub.mender.io/t/raspberry-pi-0-wifi-raspbian/215]]

# Create a Mendor Ready Master Image

Note: These instruction assume that you are maintaining a Raspbian image that serves as a "Golden" copy. This golden system serves as the input to the Mender Convert utility.  As such one must not leave any artifacts such as passwords on the golden copy.  All development is done on protected Mender enabled devices and then once the code is checked into Git it is downloaded to the golden copy.

- Reference the [[Raspberry Pi Model 3 Mender Convert Walkthrough | https://hub.mender.io/t/raspberry-pi-3-model-b-b-raspbian/140]] or the 
[[Raspberry Pi Zero W Mender Convert Walkthrough | https://hub.mender.io/t/raspberry-pi-0-wifi-raspbian/215]] to see if your target version of Raspbian and board (i.e Pi 3B or Pi Zero W) is compatible with the mender-convert utility. These websites currently (as of 8/19/2019) contain tables that show the tested versions of Raspbian.

# Install Raspbian
- [[Install Raspbian]] - You might not want to put information such as WiFi password on the system because if you distribute Mender images to the world that are built from this system then that info will go out with the distribution.
- [[Harden your Raspberry]] - As per the above comment don't put personalized information (such as changing the pi user password) on this system build.
- Use the raspi-config command line configuration editor tool to set the following items on your Raspberry Pi:
   - Enable I2C
   - Enable 1-Wire
   - Set the time zone to your local time zone - This is optional.  The default time zone is UTC but if you want things to display times in your time zone then do this.
   - Optional: Enable VNC

# Install Support Software

- ```sudo apt-get install fswebcam``` - Install fswebcam. fopd uses fswebcam to control the camera. If your system does not have a camera then you don't need to run this command.

- ```sudo apt-get install -y i2c-tools``` - this is optional. Having the i2ctools installed is handy for debugging i2c related problems.  Look [here](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial) for helpful command line i2c related utilities such as ```i2cdetect -y 1```

# Couchdb
Note: When you create the Mender image the post processing will edit and move the Couchdb database and configuration information as necessary, so the install done here is as per the standard install documented on the Couchdb website.

## Install Couchdb
- [[Install|https://github.com/ferguman/fopd/wiki/Installing-Couchdb-on-a-fopd-(i.e-local-installation)]] the desired version of Couchdb.
   - Follow the standard install advice at the above link to create a user named couchdb and to put the couchdb built couchdb environment in /home/couchdb.
   - The location of couchdb may be set in the local.ini file. Leave the location of the database directory at /home/couchdb/data.
   - The admin username/password can be set in the local.ini file. I setup the username/password: admin/fopd.
   - ```sudo usermod -a -G couchdb pi``` - Add pi to the couchdb group.

## Configure Couchdb for fopd

   - Put the couchdb server in single node mode 
   - create a database named fopd, create a user named fopd with password fopd.
   - Add this [[view |https://github.com/ferguman/fopd/blob/carrot/docs/couchdb.view.txt]] to your couchdb.  Set the Design Document value to _design/doc and set the Index name of the view to be ```attribute_value```. This view is accessed by the fopd code to query the local couchdb server for sensor readings.
   
# Install PlatformIO
- [[Install PlatformIO|https://github.com/ferguman/openag-firmware/wiki/Firmware-Installation]] - This page contains the information to install PlatformIO and to clone the openag-firmware code.  This adds support to fopd for flashing and testing the Openag Arduino Microcontroller code.

# Install fopd
- Use git to clone the fopd code:
   - ```cd ~```
   - ```git clone -b carrot https://github.com/ferguman/fopd```

- Setup a python virtual environment for your local instance of fopd.
   - ```cd ./fopd```
   - ```python3 -m venv fopd```

- Install the requisite Python packages
   - ```cd ~/fopd```
   - ```source ./fopd/bin/activate```
   - ```pip install -r requirements.txt```
ls

TODO: The service file installation can be automated.
- Install fopd Systemd Service
   - ```sudo vim /lib/systemd/system/fopd.service``` - Paste in the [[fopd service file|https://github.com/ferguman/fopd/blob/master/docs/sample_fopd_service_file.txt]]

TODO: will  need to modify the fopd code so that it doesn't freak out when it comes alive with a newly installed system with no network or configuration files or any else setup.

# Deploy Golden Copy

## Configure Golden for Deployment

   - Set the time zone.

   TODO - Move this stuff to the post processing stage.  You will have to figure out how to enable/disable systemd services via the file system - if that is even doable.
   - ```vim .bash_history``` - Edit bash shell history file and clear it out.
   - Delete all but the first two lines of /etc/wpa_supplicant/wpa_supplicant.conf
   - Follow the procedure to put the system in [[hotspot|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] mode. 
   - Edit data_location.py in the /fopd directory to set the correct values


## Capture the image of your golden fopd system

Insert your SD card in your computer and capture the image on the SD card as a file via a method such as the Direct Mender Server Image Capture or the 1 Hop Image Capture which are detailed below:

### Direct Mender Server Image Capture
- ```sudo ls``` - This command will prompt you for your password in order to gate keep root access.  The point is that the next command doesn't work if the password prompt is invoked.
- sudo dd bs=1m if=[name of the disk device e.g. /dev/rdisk2] | ssh [username@server_name e.g. alice@alice_server.local] dd of=[name of captured image file e.g. /home/alice/mender-convert/input/golden_fopd_20190908_buster_desktop_20190710.sdimg]

### 1 Hop Image Capture
- Insert the SD card that contains your golden (non-Mender) working system into your development computer's SD card reader slot.  
- ```sudo dd if=/dev/[name of disk] of=fopd.img bs=1m``` - copy the image on the SD card to your computer's hard drive where you use the assigned disk name in place of [name of disk].  On my computer the assigned name for the SD card is typically disk2 so the command that I run is ```sudo dd if=/dev/disk2 of=fopd.img bs=1m```
- ```scp fopd.img [user_name]@[build_server_url]~/mender-convert/input/fopd.img``` - I use a different machine to run mender-convert so I have to copy the image file to that machine.

## Run Mender Convert
Run the following commands on your Mender development machine:

- ```cd mender_convert```
- ```vim set_mender_convert_env.sh``` - Edit the file to contain the correct values for the mender-convert environment variables.  See the explanations below of the variable syntax. Also reference the Mender documentation.
- ```source set_mender_convert_env.sh``` - Set the environment variables that docker-mender-convert will be reading when it runs.

When you run docker-mender-convert in order generate your Mender enabled image and artifact images you will typically need to set some of the parameters based upon your local environment.

- --storage-total-size-mb - If your SD card Linux partition exceeds the default maximum size of docker-mender-convert (which as of this writing is 4000 MB per partition) then you must use the --storage-total-size-mb parameter to tell docker-mender-convert how large to make the Linux partitions.  docker-mender-convert creates two partitions each containing a copy of your Linux system and the --storage-total-size-mb parameter value must be set to a value that is large enough to accommodate both partitions and the boot partition.  See [[How to set new partition size with mender-convert|https://hub.mender.io/t/how-to-set-new-partition-size-with-mender-convert/399]] for further details.  Also note that according to my testing one cannot update a deployed Mender device with an Artificat that contains Linux partitions that are larger than the ones existing on the deployed device. This means that once you deploy a device you can no longer change the partition sizes (via a Mender update anyway).

- --tenant-token - This is private information that connects your mender disk image to your cloud mender service.  See the mender documentation for further details.

- --server-url - Much like the tenant token this is information that allows your mender enabled linux systems to find the OTA cloud update service.  In the command below I specify the current mender hosted service URL. See the mender documentation for further details.

- --device-type - Specify either ```raspberrypi3``` or ```raspberrypi0w``` depending upon which board you wish to use the mender system on.

The following command will create the mender ready image and artifact files.

- ```sudo ./docker-mender-convert from-raw-disk-image --raw-disk-image $RAW_DISK_IMAGE --mender-disk-image $MENDER_DISK_IMAGE --device-type $DEVICE_TYPE --artifact-name $ARTIFACT_NAME --bootloader-toolchain arm-buildroot-linux-gnueabihf --server-url "https://hosted.mender.io" --tenant-token $TENANT_TOKEN --storage-total-size-mb 12000```

## Post-Process the Mender Image and/or Artifact

### Device Specific Linux Files
Certain files that are part of the Linux O/S (such as hostname) must be customizable at the device level and the customizations must survive intact across device updates. Such data is referred to as ```non-fungible``` in this document.

   - The Download_Leave_01 state script needs to be installed (*.ext4 or *.stdimg) - When the Mender client sees that this file is installed then it will run it as part of it's update process.  The name tells Mender to run the script after the Download of the new image file has completed.  This script copies the files necessary to maintain non-fungible data from the retiring Linux file system to the new Linux file system.

   - Move the Couchdb data to the /data partition - Instead of copying the couchdb from the retiring Linux filesystem to the new Linux filesystem everytime a Mender update is performed, fopd adopts the strategy of locating the Couchdb on the /data partition of the Mender image. 

The [[Post Processing Utility|https://github.com/ferguman/fopd_mender_post_process]] will perform the above operations automatically.

# Create the Artifact

After post-processing an *.ext4 file it must be packaged into a Mender Artifact (*.mender).  Use the mender-artifact tool to do this.  Enter ```./mender-artifact write rootfs-image -h``` for help.

   - Install the Mender Artifact tool if necessary
      - [[Mender Artifact Documentation|https://docs.mender.io/2.1/artifacts/modifying-a-mender-artifact]] - Download and install the mender-artifact utility
   - ```cd ./fopd_mender_post_process``` - connect to the directory containing the Mender Artifact tool executable.
   - ```./mender-artifact write rootfs-image -t [device_type] -n [artifact name] -f [path of input file (*.ext4)] -o [path to output file (*.mender)]``` - Package the ext4 file into an Artifact file (a tar file).
      - [device_type] - one of raspberrypi0w, raspberrypi3, etc. See the Mender documentation for details.
      - [artifact name] - The Artifact name (-n) must correspond to the name stated inside the root file system at /etc/mender/artifact_info. See the Mender documentation for details.
   - The output file resulting from the above command is ready to deploy to fopd devices.

# Deploy the Artifact

## OTA Deployment

Files ending with the suffix .mender are artifact files. The artifact file can be uploaded to a Mender cloud service as a Release and then used in a Deployment. See the mender documentation for further information.

Note that the standard polling interval for mender clients to check for new updates is 30 minutes.
   - ```sudo mender -check-update``` - Run this command from a shell on the client in order to cause that client to immediately check for an update instead of waiting for the next polling interval.
   -```sudo vim /etc/mender/mender.conf``` - The polling interval is a parameter stored in this file. One can edit the file in order to change the polling interval.  The Mender service should be restarted in order to pick up the new polling interval.

## Manually Deployment

TBD

# Install the Mender Image

For new system installs you will want to use an *.sdimg file.

Note that using uboot has the side effect that the MAC address Raspbian uses is locked after first boot. So if you boot on one Raspberry Pi board and then move the SD card to a different board the MAC address from the first card will continue to be used by Raspbian on the 2nd card. This causes the two boards to have the same IP address when powered onto the network at the same time. It also causes Mender to reject the authorization requests of the 2nd card if the 1st card has been previously authorized. See [[here|https://hub.mender.io/t/mac-address-seems-to-be-getting-hardcoded-onto-the-sd-card/514/11]]

   - [[Burn the image onto an SD card|TBD]]
   - [[Configure the new fopd|Install fopd dill cloud version]]
   - [[Authorize the new device on the Mender cloud server|TBD]]
   - [[Register the new device on the fopd cloud server|TBD]]
