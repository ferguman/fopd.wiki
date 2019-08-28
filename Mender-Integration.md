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

- Create the desired Raspbian release and configure as per this wiki [TODO: add links]

- [[Install|https://github.com/ferguman/fopd/wiki/Installing-Couchdb-on-a-fopd-(i.e-local-installation)]] the desired version of Couchdb.
   - The location of the couchdb may be set in the local.ini file.
   - The admin username/password can be set in the local.ini file. I setup the username/password: admin/fopd.
   - Put the couchdb server in single node mode, create a database named fopd, create a user named fopd with password fopd. Add the view that allows the fopd code to query the db for sensor readings.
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
   - Clone fopd
   - Setup the python environment
   - Install all the python dependencies

- Install fopd Systemd Service

[TODO: This mender boot service stuff is pending deletion if the Mender state script testing is successful.]
- Install Mender boot Service

The [[fopd Mender boot script|https://github.com/ferguman/fopd/blob/master/fopd_mender_boot.py]] is meant to be run at boot time by a [[systemd service|https://github.com/ferguman/fopd/blob/master/docs/fopd_mender_boot.service]].  This scripts replaces the hostname and hosts files in /etc with copies stored at /data/etc. This ensures that the fopd maintains its local value for the hostname across Mender updates.

   - Setup and enable the fopd_mender_boot.service file.

# Deploy Golden Copy

## Configure Golden for Deployment

   - Set the time zone.
   - Delete all but the first two lines of /etc/wpa_supplicant/wpa_supplicant.conf
   - Follow the procedure to put the system in [[hotspot|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] mode. 
   - Edit data_location.py in the /fopd directory to set the correct values

## Capture the image of your golden fopd system
- Insert the SD card that contains your golden (non-Mender) working system into your development computer's SD card reader slot.  
- ```sudo dd if=/dev/[name of disk] of=fopd.img bs=1m``` - copy the image on the SD card to your computer's hard drive where you use the assigned disk name in place of [name of disk].  On my computer the assigned name for the SD card is typically disk2 so the command that I run is ```sudo dd if=/dev/disk2 of=fopd.img bs=1m```
- ```scp fopd.img [user_name]@[build_server_url]~/mender-convert/input/fopd.img``` - I use a different machine to run mender-convert so I have to copy the image file to that machine.

## Run Mender Convert
Run the following commands on your Mender development machine:

- ```cd mender_convert```
- ```vim set_mender_convert_env.sh``` - [TODO: Add a sample template of this file] Create a bash script to hold the mender-convert environment variables. Setup your environment variables to be correct.
- ```source set_mender_convert_env.sh``` - Set your environment variables.

When you run docker-command-convert in order generate your Mender enabled image and artifact images you will typically need to set some of the parameters based upon your local environment.

- --storage-total-size-mb - If your SD card Linux partition exceeds the default maximum size of docker-mender-convert (which as of this writing is 4000 MB per partition) then you must use the --storage-total-size-mb parameter to tell docker-mender-convert how large to make the Linux partitions.  docker-mender-convert creates two partitions each containing a copy of your Linux system and the --storage-total-size-mb parameter value must be set to a value that is large enough to accommodate both partitions and the boot partition.  See [[How to set new partition size with mender-convert|https://hub.mender.io/t/how-to-set-new-partition-size-with-mender-convert/399]] for further details.  Also note that according to my testing one cannot update a deployed Mender device with an Artificat that contains Linux partitions that are larger than the ones existing on the deployed device. This means that once you deploy a device you can no longer change the partition sizes (via a Mender update anyway).

- --tenant-token - This is private information that connects your mender disk image to your cloud mender service.  See the mender documentation for further details.

- --server-url - Much like the tenant token this is information that allows your mender enabled linux systems to find the OTA cloud update service.  In the command below I specify the current mender hosted service URL. See the mender documentation for further details.

- --device-type - Specify either ```raspberrypi3``` or ```raspberrypi0w``` depending upon which board you wish to use the mender system on.

The following command will create the mender ready image and artifact files.

- ```sudo ./docker-mender-convert from-raw-disk-image --raw-disk-image $RAW_DISK_IMAGE --mender-disk-image $MENDER_DISK_IMAGE --device-type $DEVICE_TYPE --artifact-name $ARTIFACT_NAME --bootloader-toolchain arm-buildroot-linux-gnueabihf --server-url "https://hosted.mender.io" --tenant-token $TENANT_TOKEN --storage-total-size-mb 12000```

## Post Process the Mender Image and/or Artifact

[[Post Processing Utility|https://github.com/ferguman/fopd_mender_post_process]]

# Deploy the Artifact

## OTA Deployment

docker-mender-convert will create three files in the folder named output.  The file ending with the suffix .mender is an artifact file. The artifact file can be uploaded to a Mender cloud service as a Release and then used in a Deployment. See the mender documentation for further information.

Note that the standard polling interval for mender clients to check for new updates is 30 minutes.  One can run ```mender -check-update``` from a shell on the client in order to cause that client to immediately check for an update. (TBD - This needs to be tested on a fopd device)

## Manually Deployment

TBD

# Install the Mender Image

For new system installs you will want to use the *.sdimg file that docker-mender-convert creates.

   - [[Burn the image onto an SD card|TBD]]
   - [[Configure the new fopd|Install fopd dill cloud version]]
   - [[Authorize the new device on the Mender cloud server|TBD]]
   - [[Register the new device on the fopd cloud server|TBD]]
