- Introduction
This guide is for local installation of a couchdb instance. It has been successfully tested on the Raspberry Pi Model 3B running the ```buster``` release of Raspbian.

- Install Couchdb
   - Follow the instructions at [[Couchdb Installation | http://docs.couchdb.org/en/stable/install/unix.html#debian-based-systems]] to install Couchdb from source.  Note that before you follow the instructions you have to download the couchdb source code.  You can find the source by clicking the Download button at the [[couchdb website|http://couchdb.apache.org/]].  My download commands are shown below for reference but they are specific to version 2.3.1 and thus will be outdated in the future.

       - ```wget http://apache-mirror.8birdsvideo.com/couchdb/source/2.3.1/apache-couchdb-2.3.1.tar.gz```
       - ```tar -xvf apache-couchdb-2.3.1.tar.gz```

   - The install instructions contain a link to [[First Time Setup |http://docs.couchdb.org/en/stable/setup/index.html#setup]]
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
   - Create a user account especially for accessing your fopd couchdb database. One way to do this is with a curl command. If you use the [[sample curl command|https://github.com/ferguman/fopd/blob/carrot/docs/new_user_curl_command.txt]] be sure to put in your specific username and password into the sample before executing it.  Remember the username and password. You will need them for your fopd configuration file.

- Replication
Replication is optional. If you intend to connect to a cloud provider to replicate your food computer's database then see [[Couchdb Replication]].
