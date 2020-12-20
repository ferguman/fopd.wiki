# Network Requirements

- By default the Mender client will use ports 443 and 9000 to connect to the server.  Your network must support outgoing connections on these ports.

- MQTT enabled functions (such as cloud storage of data and remote control) require outgoing connections on port 8883.

- Web Service enabled functions (such as cloud storage of images) require outgoing connections on port 443.

# Create SD Card

- Download fopd mender image
- Burn to SD Card
- Boot SD Card

# Access the fopd hotspot
[TODO: P.. If wifi credentials are on the machine then attempt to connect via wi-fi and if that fails revert to Hotspot functionality.]
[TODO: Add a web form on the fopd website for specifying wi-fi credentials]

- Look for a Wi-Fi network named ```fopd``` and connect to it using the password that came with your download or x(df43ka if you don't have a custom password for your download.  How you do this depends on your system (e.g. Mac OS X, Windows, IOS, Android, etc).

- ```ssh pi@fopd.local``` - The default password for pi is ```raspberry```

# Restrict Access to ssh key based clients

This is step is optional.

[TBD: Add a URL to a resource that explains what ssh key based access is and has links or instructions on how to setup (for mac or pc) and use it.]

In this step we will setup the fopd to allow you to authenticate via ssh and then we will lock the pi account.  Be careful when you do these steps. If you don't have the configuration setup correctly then you will be locked out after you reboot the pi.  Test ssh access before you close the shell used to perform the following steps.
   - ```scp .ssh/[your public key file] pi@[your fop url or IP #]:~/.ssh/authorized_keys``` - Make your public key the only access key.
   - ```chmod 700 ~/.ssh/``` - Tighten the permissions.
   - ```chmod 600 ~/.ssh/authorized_keys``` - Tighten the permissions.
   - ```sudo vim /etc/ssh/ssh_config``` - Edit the ssh configuration file and set the PasswordAuthentication flag to ```no```. This will disable password based access.  The line of the file containing the PasswordAuthentication flag should look like the text below:
      - ```PasswordAuthentication no```
   - ```sudo passwd -l pi``` - disable pi from logging into the fopd device.
   - ```sudo systemctl restart sshd``` - Restart the ssh daemon.
   - Open another shell on your client machine and confirm that you can logon to the Pi using your ssh key.
   - ```sudo reboot now```

# Configure Raspbian

[TODO - Make this automatic so that names like fopd_1324 are issued automatically at first boot]

   In this step you will change values such as host name and the pi password to be values personal to your fopd.  These values are maintained by Linux. 

   - Change hostname
      - ```cd /etc```
      - ```sudo vim hosts``` - change fopd to your chosen device name. Note that some characters such as the underscore (_) do not appear to be allowed in hostnames.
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

# Configure fopd

## Auto-Configuration

The fopd allows configuration functions to be invoked via the pending_initialization array in the system_state.json file.  Any pending initializations are performed when your fopd system starts after which
the initializations are no longer performed.

To perform the Auto-Configurations simply run your fopd system.

```
{
   "pending_initialization": [
      {"cmd":"create_private_key", "args":{"mode":"auto", "reset_after":true}},
      {"cmd":"reset_couchdb_passwords", "args":{"reset_after":false}}
   ]
}
```

## Manual Configurations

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

### JWT
Required for cloud operations such as camera image upload, otherwise optional.

- Add the following 2 variables to you config.py file:

```
# ############## JWT Settings ##############
# 64 byte device secret key shared with server
hmac_secret_key_b64_cipher = [encrypted hmac secret key] 
# Server's jose ID (sent in the aud field)
fop_jose_id=[UUID]
```

### Camera(s)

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

### MQTT Configuration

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

- make sure couchdb is the owner and group values for the /data/fopd/couchdb directory.









