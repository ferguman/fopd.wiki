# Prerequisites

## Python Packages

- Make sure that you have Python 3 installed and the version is greater than or equal to 3.5
   - To install a particular version of Python 3 do the following. Note that if you decide to build Python from source then it will take awhile on a Raspberry Pi so devote some time to it.
      - Download the desired version from [[python.org downloads page|https://www.python.org/downloads/]]
      - Follow the instruction at [[python linux build procedure|https://docs.python.org/3.7/using/unix.html#on-linux]]

- Clone the fopd code
   - ```cd ~```
   - ```git clone -b carrot https://github.com/ferguman/fopd```

- Setup a python virtual environment for your local instance of fopd.
   - ```cd ./fopd```
   - ```python3 -m venv fopd```

- Install the requisite Python packages
   - ```cd ~/fopd```
   - ```source ./venv/bin/activate```
   - ```pip install -r requirements.txt```

- Install Couchdb
   - Follow the instructions at [[Couchdb Installation | http://docs.couchdb.org/en/2.2.0/install/index.html]]
   - The install instructions contain a link to [[First Time Setup |http://docs.couchdb.org/en/2.2.0/install/setup.html#install-setup]]
      - Configure as a single node
      - create an admin account: username: admin, password: pick a hard password and put it somewhere safe
      - bind to 127.0.0.1 - this will limit access to couchdb to the local system.
   - Setup Couchdb as system service
      - Instead of using runit to run couchdb as a daemon set it up as a systemd server.  A sample service file is pasted below:
<code>
[Unit]
Description=System-wide CouchDB instance
Wants=network-online.target
After=network-online.target

[Service]
RuntimeDirectory=/home/couchdb
User=couchdb
ExecStart=/home/couchdb/bin/couchdb
Restart=on-failure

[Install]
WantedBy=multi-user.target```
</code>
      - create file in /lib/sytemd/system/ named couchdb.service.  Put content in it similar to the above service file content but edited if necessary for your installation.
      - ```sudo systemctl enable couchdb``` - This enables the service to be automatically started each time your system boots.
      - ```sudo systemctl start couchdb``` - Manually start your couchdb instance.



- Test and the Couchdb Installation
   - ```cd /usr/local/lib/couchdb```
   - ```./lib/couchdb``` - This will start couchdb in the terminal window and you will see the couchdb log entries spewing directly to this window. We are just testing now. Later on we will install Couchdb as a Systemd service.
   - In a different terminal window run ```curl localhost:5984``` - You should see the response from the Couchdb web server and it should look 'all good' -> ```{"couchdb":"Welcome","version":"2.2.0","git_sha":"2a16ec4","features":["pluggable-storage-engines","scheduler"],"vendor":{"name":"The Apache Software Foundation"}}```
   - Optional: Test Futon access
       - Create an ssh tunnel from your workstation to the couchdb server by executing this command in a terminal on your workstation: ```ssh -L5984:localhost:5984 pi@germ.local``` - replace germ.local with either the IP address or domain name of your couchdb server.  This command tells the ssh terminal to listen on the workstation for network traffic to/from port 5984 (the first occurrence of 5984 in the above command) and to send it untouched through the ssh connection to the couchdb server and send it to localhost:5984 once it gets to the couchdb server.
      - In a web browser on your workstation visit ```http://localhost:5984/_utils/```. You should see the Fauxton web interface.

- Configure Couchdb
   - turn off the admin party
   - create the fc database
   - create a food computer user
   - Setup couchdb replication 
Replication is optional. If you intend to connect to a cloud provider to replicate your food computer's database then do the following:
      see [[Couchdb Replication]]
