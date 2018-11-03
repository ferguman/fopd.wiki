# Prerequisites

# Raspbian
- [[Install Raspbian]]
- [[Harden your Raspberry]]
- ```sudo raspi-config``` - This invokes the rasperberry pi configuration program.  Browse around and set things to you liking.  For use as a food computer be sure to enable the following interfaces:
   - Set your time zone to be the correct value
   - camera
   - I2C

# fopd
Use git to clone the fopd code:
   - ```cd ~```
   - ```git clone -b carrot https://github.com/ferguman/fopd```

## Python

- ```python3 --version``` - Make sure that you have Python 3 installed and the version is greater than or equal to 3.5
   - To install a particular version of Python 3 do the following. Note that if you decide to build Python from source then it will take awhile on a Raspberry Pi so devote some time to it.
      - Download the desired version from [[python.org downloads page|https://www.python.org/downloads/]]
      - Follow the instruction at [[python linux build procedure|https://docs.python.org/3.7/using/unix.html#on-linux]]

- Setup a python virtual environment for your local instance of fopd.
   - ```cd ./fopd```
   - ```python3 -m venv fopd```

- Install the requisite Python packages
   - ```cd ~/fopd```
   - ```source ./venv/bin/activate```
   - ```pip install -r requirements.txt```

- Install fopd
   - ```cd ~fopd```
   - ```source ./fopd/bin/activate```
   - python fopd.py - At this point fopd will detect that it has not been run before and it will start to ask you questions. If you ever get stuck and need to get back to this point then simply delete the files in the config folder and start over.  Of course once you get things running you should never delete the files in the config folder because then you will lose a lot things such as your private key which could make it impossible to get back to where you were.
      - private key

- Install Couchdb
If your fopd is going to use any features that require a couchdb then following the instructions below to install it.
   - Follow the instructions at [[Couchdb Installation | http://docs.couchdb.org/en/2.2.0/install/index.html]]
      - The instructions suggest creating a usernamed couchdb and then putting the couchdb exectuables in this user's home directory. If you do this then be warned that you will be seeing paths such as ```home/couchdb/couchdb/bin/couchdb``` in your console and systemd files.  It all works fine but it is a _hella lot a couchdb_.
   - The install instructions contain a link to [[First Time Setup |http://docs.couchdb.org/en/2.2.0/install/setup.html#install-setup]]
      - Configure as a single node
      - create an admin account: username: admin, password: pick a hard password and put it somewhere safe. You will need this account information (i.e. the username and password) when you want to perform admin activities on your couchdb installation.
      - bind to 127.0.0.1 - this will limit access to couchdb to the local system.
   - Setup Couchdb as system service
      - Instead of using runit to run couchdb as a daemon set it up as a systemd server.  [[sample service file|https://github.com/ferguman/fopd/blob/carrot/docs/sample_couchdb_service_file.txt]]
      - create file in /lib/sytemd/system/ named couchdb.service.  Put content in it similar to the above service file content but edited if necessary for your installation.
      - ```sudo systemctl enable couchdb``` - This enables the service to be automatically started each time your system boots.
      - ```sudo systemctl start couchdb``` - Manually start your couchdb instance. Use ```stop``` in the forgoing command to stop the service. Use ```restart``` to stop and then start it.
      - ```sudo systemctl status couchdb``` - To see the status of couchdb
      - ```sudo journalctl -u couchdb``` - To see the log file for the couchdb service.

   - Remote Futon Access
       - Create an ssh tunnel from your workstation to the couchdb server by executing this command in a terminal on your workstation: ```ssh -L5984:localhost:5984 pi@germ.local``` - replace germ.local with either the IP address or domain name of your couchdb server.  This command tells the ssh terminal to listen on your workstation for network traffic from port 5984 (the first occurrence of 5984 in the above command) and to send it untouched through the ssh connection to the couchdb server and once there to send it to localhost:5984.
      - In a web browser on your workstation visit ```http://localhost:5984/_utils/```. You should see the Fauxton web interface.

- Couchdb Configuration
   - Use the Fauxton interface to create a new database for your fopd device.  You will need the name of this database when you configure your fopd.
   - Create a user account especially for accessing your fopd couchdb database. One way to do this is with a curl command. If you use the [[sample curl command|https://github.com/ferguman/fopd/blob/carrot/docs/new_user_curl_command.txt]] be sure to put in your specific username and password into the sample before executing it.
      - ```
curl -X PUT http://localhost:5984/_users/org.couchdb.user:[Put username here] \
     -H "Accept: application/json" \
     -H "Content-Type: application/json" \
     -d '{"name": "[put username here]", "password": "[put password here]", "roles": [], "type": "user"}'
```
   - Replication
Replication is optional. If you intend to connect to a cloud provider to replicate your food computer's database then see [[Couchdb Replication]].
