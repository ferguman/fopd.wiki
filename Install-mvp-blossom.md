# Introduction

The installation of mvp blossom assumes that you have an SSH accessible Raspberry PI running Raspbian on an MVP II compatible hardware system with all fans, lights, etc in working order and connected to the PI as per the MVP II build instructions.

The following two pages cover installing Raspbian and making security related changes. If you build your system starting with a blank SD card then goto follow the instructions contained in these two pages and then come back to this page to install the blossom version of the mvp code.

[[Install Raspbian]]<br>
[[Harden your Raspberry]]<br>

# Install blossom

## Hardware Configuration

Use the raspi-config command line configuration editor tool to set the following items on your Raspberry Pi:
- Enable I2C
- Enable 1-Wire
- Set the time zone to your local time zone - This is optional.  The default time zone is UTC but if you want things to display times in your time zone then do this.

Detailed instructions are given below for making the above changes but you may find it easier just to run the```sudo raspi-config``` command and then poke around on your own to get the job done. In other words it's self explanatory.

- Connect to your pi via ssh
- ```sudo raspi-config``` - this command will open the configuration editor. See screen shot below (TBD - need screen shot). Use your arrow keys and the tab button to navigate in this editor.
   - select ```5 Interfacing Options``` and then press your Return (aka Enter) key.
      - select ```P5 I2C`` and then press Return.
      - select ```yes``` and then press Return. At this point you should see a screen that says something like ```The ARM I2C interface is enabled```.
      - select ```ok``` and hit return at the above referenced dialog box. You should be taken back to the top level menu.
   - select ```5 Interfacing Options``` and then press your Return (aka Enter) key.
      - select ```P7 1-Wire``` and then press Return.
      - select ```yes``` and then press Return. At this point you should see a screen that says something like ```The one-wire interface is enabled```. Press return to close this dialog.
   - select ```4 Localisation Options``` and then press Return.
      - select ```I2 Change Timezone``` and then press Return.  Note your screen may change back to the shell for a few seconds. Don't panic. Wait for the system to refresh the screen back to the raspi-config interface.
      - Select your country and press Return. (Note if you live in the USA then select US. Don't select America. If you select America then these detailed instructions go off track, however you can still get the job done).
      - Select your time zone and then press Return

   - select ```<Finish>``` and press Return to exit the configuration editor. The system may ask you if you want to reboot in which case reboot and then re-establish and ssh shell on your Pi after it reboots.

## Install Requisite Software

### fswebcam
```sudo apt-get install fswebcam```

### i2ctools
```sudo apt-get install -y i2c-tools``` - this is optional. Having the i2ctools installed is handy for debugging i2c related problems.  Look [here](https://learn.sparkfun.com/tutorials/raspberry-pi-spi-and-i2c-tutorial) for helpful command line i2c related utilities such as ```i2cdetect -y 1```

### git
- ```sudo apt-get upgrade git``` - this command will check that you have the newest version of the git software along with all dependencies. Follow the prompts to get your system upgraded.

### python 3
Make sure you are running python 3.5 and that it is up to date.
```python3 --version``` - will show your python version. If your version number is less than 3.5 then upgrade to
the latest version of python.
TBD: Need instructions on how to verify that python 3 is installed an up to date.

### MQTT Paho Client
```pip3 install paho-mqtt```

### pygal
```pip3 install pygal```

### smbus2
```pip3 install smbus2```

### Install couch db
Unfortunately this is currently a lengthy process. See [here](https://www.hackster.io/mehealth-ch/installing-couchdb-on-raspbian-stretch-ccb2a7) or [here](https://andyfelong.com/2017/09/couchdb-2-1-on-raspberry-pi-raspbian-stretch/)

After you install couchdb then follow the [couchdb setup instructions](http://docs.couchdb.org/en/latest/install/setup.html)

The installation that I performed left the configuration files at /home/couchdb/etc.

### Limit Futon to localhost
- ```sudo vim /home/couchdb/etc/local.ini```
   - Change the contents of local.ini to include the following two settings: 
      - ```port = 5984```
      - ```bind_address = 127.0.0.1```
- Confirm that you can use an SSH tunnel to view the Futon interface running on your pi
   - Open a shell on your local machine and enter this command: ```ssh -L5984:127.0.0.1:5984 pi@[your_pis_ip_address]``` - This command will open an SSH tunnel between your machine and your pi. On my setup the I used the command: ```ssh -L5984:127.0.0.1:5984 pi@mvp1.local```
   - Now open a web browser on your local machine and surf to ```http://localhost:5984/_utils/``` - Due to the magic of ssh tunneling you should see the Futon web interface for your pi.


Note: See the systemd information further down in this post for instructions on creating a service that starts couchdb automatically every time your pi boots. 

## Download Blossom Software

- ```cd ~```
- ```git clone https://github.com/futureag/mvp```
- ```cd mvp```
- ```git checkout blossom```

### Install the mvp couchdb
- ```sudo -i -u couchdb /home/couchdb/bin/couchdb``` - this commands runs the couchdb service. Skip this step if you already have it running.
In a separate shell do the following
- ```cd ~/mvp```
Note in the commands below you will need to fill in the couch db admin username and password that you created when you setup your couchddb.
- ```curl -X PUT http://[admin_username]:[admin_password]@localhost:5984/mvp_sensor_data```
- ```curl -X PUT http://[admin_username]:[admin_password]@localhost:5984/mvp_sensor_data/_design/doc --upload-file ./setup/view.txt```

## Run the mvp component programs

- In order to get a feel for the mvp software components open three ssh shells on your RP and run the three mvp component software applications (couchdb, web server, and mvp):
   - In 1st shell
      - ```sudo -i -u couchdb /home/couchdb/bin/couchdb```
   - In 2nd shell
      - ```cd ~/openag-mvp/```
      - ```python3 web_server.py```
   - In 3rd shell 
      - ```cd ~/openag-mvp/```
      - ```python3 mvp.py```
- In order to view the log file generated by mvp.py open a fourth shell and do the following:
   - ```cd /log```
   - ```tail -F mvp.log```

## Configure your installation
The first time you run mvp.py and mvp_webserver.py they automatically create configuration files in the config directory.  These files should work "out of the box".  Edit these files to review and/or change the configuration settings. 

## Run the mvp components as systemd services
In order to have all three mvp software components (couchdb, web server, and mvp.py) automatically start one can set them up as systemd services.  See method 3 in [this guide](https://www.dexterindustries.com/howto/run-a-program-on-your-raspberry-pi-at-startup/).  Further information on systemd is available [here](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units).

### Sample couchdb systemd service file
[Unit]<br>
Description=System-wide CouchDB instance<br>
Wants=network-online.target<br>
After=network-online.target<br>
<br>
[Service]<br>
RuntimeDirectory=/home/couchdb<br>
User=couchdb<br>
ExecStart=/home/couchdb/bin/couchdb<br>
Restart=on-failure<br>
<br>
[Install]<br>
WantedBy=multi-user.target<br>

### Sample Web Server and MVP service files
Refer to the comments in the files web_server.py and mvp.py for sample systemd service file content.
 
### Auto start the mvp components
Tell sytemd to automatically start the mvp services every time linux boots.  Do this using the ```enable``` command:

```sudo systemctl enable couchdb.service```<br>
```sudo systemctl enable mvp.service```<br>
```sudo systemctl enable mvp_webserver.service```<br>




