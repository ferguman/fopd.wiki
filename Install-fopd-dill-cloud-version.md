# Create SD Card

- Download fopd mender image
- Burn to SD Card
- Boot SD Card

# Access the fopd hotspot
[TODO: P.. If wifi credentials are on the machine then attempt to connect via wi-fi and if that fails revert to Hotspot functionality.]
[TODO: Add a web form on the fopd website for specifying wi-fi credentials]

- Look for a Wi-Fi network named ```fopd``` and connect to it using the password that came with your download or x(df43ka if you don't have a custom password for your download.  How you do this depends on your system (e.g. Mac OS X, Windows, IOS, Android, etc).

- ```ssh pi@fopd.local``` - The default password for pi is ```raspberry```

# Lock pi Account

[TBD: Need to add pi locking to the fopd mender post processing so that the pi account doesn't get unlocked by mender updates.]

[TBD: Need a resource that explains what ssh key based access is and has links or instructions on how to setup (for mac or pc) and use it.]

In this step we will setup the fopd to allow you to authenticate via ssh and then we will lock the pi account.  Be careful when you do these steps. If you don't have the ssh file setup correctly then you will be locked out after you lock the pi account.  Test ssh access before you close the shell used to perform the following steps.
   - ```sudo vim /home/pi/.ssh/authorized_keys``` - Add your public key to this file.
   - ```sudo passwd -l pi```

# Configure Raspbian

[TODO - Make this automatic so that names like fopd_1324 are issued automatically at first boot]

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
In this step you will setup your Wi-Fi credentials on the fopd and then switch your fopd from being a hot spot to being a Wi-Fi client.  Note that if your fopd has an Ethernet port then you can simple connect to your network via this port and turn off the hot spot.

   - ```sudo vim /etc/wpa_supplicant/wpa_supplicant.conf``` - Edit this file to contain the correct Wi-Fi information for your fopd.  A sample file is copied below.  Note that you will have to set your country, ssid, and psk to values that match your network.  The sample file contains a hashed psk.  Google wpa_supplicant to learn more about how to create this file and hashed psk values.  You could put your wifi password directly in this file but it is not recommended as this practice causes your password to be made vulnerable at multiple spots (e.g. on the SD card, in your editor's backup logs, etc).

   - I don't believe the Raspberry Pi's currently support 5 G radios.  I tested with 2.4 G and things worked. I tested with 5 G and this stuff did not work.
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
 
   - Follow the instructions at [[Switch from Access Point to Wireless Client|https://github.com/ferguman/fopd/wiki/Wireless-Access-Point]] in order to turn off your hotspot and enable the Wi-Fi client.

## TODO: Select fopd Wi-Fi Mode

There are 2 modes: Auto and Manual
Note that the Wi-Fi switch turns on the Wi-Fi and switches the mode to manual.  This allows one to gain access to the Raspberry Pi via the fopd Wi-Fi when network access is lost.

# Couchdb

In this section you will change the admin and fopd user passwords for your couchdb.

## Admin User

- ```sudo chown -R couchdb:couchdb /data/fopd/couchdb```
- ```vim /home/couchdb/etc/local.ini``` - Search for the line that starts the admin section: ```[admins]```. The line beneath this section marker will look like ```admin = foobar```.  Change foobar which is the password for the couchdb admin user to something else. Keep a record of the new password. You will need it when you want to administer your couchdb.
- ```sudo systemctl restart couchdb```

## fopd User

- Set up a loop back in order to connect to the fopd Couchdb server
   - ```ssh -L 5984:127.0.0.1:5984 pi@[IP or hostname of your fopd]``` - This command sets up a local ssh port forward from the local port 5984 to the jump server p@[]. The jump server connects to 127.0.0.1:5984 which is its couchdb Fauxton website.
   - Open a browser on your laptop and goto ```http://127.0.0.1:5984/_utils```
   - Login Fauxton as the admin user
   - You should now see the Couchdb Fauxton web interface in your browser
   - Open the ```_users``` database.
   - Open the document named ```org.couchdb.user:fopd```. You will see a document that looks like the one below:
```
{
  "_id": "org.couchdb.user:fopd",
  "_rev": "1-e728ddee089a34c14117369b02f1f2d6",
  "name": "fopd",
  "roles": [],
  "type": "user",
  "password_scheme": "pbkdf2",
  "iterations": 10,
  "derived_key": "4f5e946c4f1b769fc71e684f57477fdef12022a7",
  "salt": "0952695febdad02eea1d123ceb80d4b1"
}
```
   - Delete the lines that contain password_scheme, iterations, derived_key, and salt.
   - Add the following line to the document: "password":"your new password for the fopd user". Remember the value of your new password. You will need it when you configure the fopd software for your grow device. 

# Configure fopd

## Initial Configuration
[TODO: Move the initial configuration creation to the Mender post processing stage]

- ```cd ~/fopd```
- ```source fopd/bin/activate``` - Open up the local Python environment to the current shell
- ```python fopd.py -u create_private_key``` - This command will create a random private key that is unique to your fopd device and store it in a binary file named private_key located at the location specified by the value of the configuration_directory_location variable. This variable is stored in the file named data_location.py which is located in the fopd directory.
- Create the initial configuration file at ```/data/fopd/config/config.py```
   - Here is the text to put in that file.  Replace variables with your local values.
```
# fopd configuration

# UUIDs:
#   To generate random UUIDs run 'python fopd.py -u create_random_uuid' from the fopd Python environment. 

version = 'albatross'

from logging import DEBUG, INFO, WARNING, ERROR, CRITICAL

device_name = 'fopd'
device_id = [UUID] 

system = {'name': device_name, 'device_id': device_id, 'resources':[]}
```

## Hardware Configuration

### MVP Compatible Food Computer
The hardware controller for the MVP [TODO: need link to MVP] is copied below. Add it to your configuration file. Other controllers are fc1 [TODO: add link] and fc2 [TODO; add linke] or write your own for your custom hardware [add link].

```
hc = {'imp':'python.raspberry_pi.rp_hw_controller',  'enabled':'True', 'daemon':'False',
               'args':{'name':'hc', 'log_level':INFO, 'device_id':device_id,
                       'i2c_bus':[{'sensor_module':'devices.si7021', 'sensor_name':'si7021', 'device_id':device_id,
                                   'device_name':device_name, 'attributes':[
                                   {'attribute':'humidity', 'value_name':'humidity', 'units':'Percentage',
                                    'subject':'air', 'subject_location_id':'c0b1d0dc-66a4-46da-8aec-cc308a3359a1'},
                                   {'attribute':'temperature','value_name':'air_temp', 'units':'Celsius', 
                                    'subject':'air', 'subject_location_id':'c0b1d0dc-66a4-46da-8aec-cc308a3359a1'}]}],
                       'controls':[{'type':'digital_pin','name':'grow_light', 'pin_num':29, 'active_high':True,
                                    'default':'off', 'camera_pose':'on'},
                                   {'type':'digital_pin', 'name':'vent_fan', 'pin_num':35, 'active_high':True,
                                     'default':'off'}]}}
```

## Local Web Server
Your fopd can server a local web page that allows you to configure and operate your device.

- Add the following to your config.py file:
```
local_web_site =  {'imp':'web.flask_app', 'enabled': True, 'daemon':True, 
                   'args':{'name':'flask','port':5000, 'host':'127.0.0.1', 'chart_list_source':None}}
```
- Add the local_web_site resource to your resource list in the config.py file.
```
system = {'name': device_name, 'device_id': device_id, 
          'resources':[mqtt_res, local_web_site]}
```

## JWT
Required for cloud operations such as camera image upload, otherwise optional.

- Add the following 2 variables to you config.py file:

```
# ############## JWT Settings ##############
# 64 byte device secret key shared with server
hmac_secret_key_b64_cipher = [encrypted hmac secret key] 
# Server's jose ID (sent in the aud field)
fop_jose_id=[UUID]
```

## Camera(s)

You can add one or more cameras to your fopd using the code below as a template. cameras can have 0, 1 or more subscribers which are specified as a Python tuple in the args dictionary keyed as 'subscribers'.

- Add the following code to your config.py file and customize it for you fopd:

```
# ######### Camera Controller #########

fopcw_upload_url = [url of upload page e.g. 'https://www.kitten.com/upload']
camera_device_id = [UUID of this fopd's camera]

cc = {'imp':'python.camera_controller', 'enabled': True, 'daemon':False,
      'args':{'name':'camera','enable':True, 'log_level':INFO, 'pose_on_cmd':"hc.cmd('cp', 'on')",
              'pose_off_cmd':"hc.cmd('cp', 'off')",
              'subscribers':({'sub':'LocalWebServer', 
                              'args':{'name':'local_website','frequency':r'08\d\d',
                                      'take_picture_on_start':True, 'destination_dir':local_web_chart_location}},
                             {'sub':'FopCloudStorage', 
                              'args':{'name': 'image_uploader','frequency':r'\d\d\d0',
                                      'url':fopcw_upload_url, 'take_picture_on_start':True,
                                      'device_id':camera_device_id}})}}
```

- Add the camera resource to the resource list in config.py:

```
system = {'name': device_name, 'device_id': device_id, 'resources':[..., cc]}
```

### Camera Subscribers

#### LocalWebServer
The LocalWebServer transfers the incoming pictures from the camera to the local web site directory so that images can be viewed via the local web site.

#### FopCloudStorage
In order to enable the FopCloudStorage subscriber you will need to do the following:
   - Configure a server to process incoming image upload posts.  These posts contain a unique camera_device_id and are authenticated via JWT (which means you will need to configure the upload server with a hmac_secret_key and fop_jose_id that matches the values used on this fopd. In addtion you will need to register this fopd and camera with that upload server.

## MQTT Configuration

Enable MQTT to connect your fopd to the cloud. Note you must have a compatible MQTT broker account. Skip this step is you are not going to enable MQTT on your fopd.

- Add the following lines to your config.py file:

```
# ########### Cloud Settings
organization_guid='dac952cd-8968-4c26-a508-813861015995'

# ########### MQTT Settings #############
mqtt_url = '[The url of your mqtt broker]'
mqtt_port = [The port number of your MQTT broker (typically 8883)]
mqtt_username = '[your broker account username]'
mqtt_password_b64_cipher = [The binary 64 encoded encrypted password for your broker account]

mqtt_res = {'imp':'python.mqtt_client', 'enabled': True, 'daemon':False,
            'args':{'name':'mqtt','enable':True, 'organization_id': organization_guid, 'log_level':INFO,
                    'client_create_retry_interval': 30,
                    'mqtt_password_b64_cipher':mqtt_password_b64_cipher,
                    'mqtt_client_id':device_id, 'mqtt_username':mqtt_username, 'mqtt_url':mqtt_url,
                    'mqtt_port':mqtt_port}}
```
- Change the ```system = ...``` line of your fopd to include the ```mqtt_res``` dictionary (see above) in the resource list.

``` 
system = {'name': device_name, 'device_id': device_id, 
          'resources':[mqtt_res]}
```

## Local Couchdb
[TODO - The fopd initialization code should set these variables]

Your fopd comes with a local Couchdb installed. Put the Couchdb access information and credentials into your configuration file by adding the following 3 variables to your config.py file.

```
# ########## Couchdb Settings ###########
local_couchdb_url = [url and db name - typically: 'http://localhost:5984/fopd']
couchdb_username_b64_cipher = [binary 64 encoded encrypted username] 
couchdb_password_b64_cipher = [binary 64 encoded encrypted password]
```

- make sure couchdb is the owner and group values for the /data/fopd/couchdb directory.









