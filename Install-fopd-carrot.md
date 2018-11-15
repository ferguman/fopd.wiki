# Prerequisites

You must have a fopd compatible device.

# Raspbian
- [[Install Raspbian]]
- [[Harden your Raspberry]]
- ```sudo raspi-config``` - This invokes the rasperberry pi configuration program.  Browse around and set things to you liking.  For use as a food computer be sure to enable the following interfaces:
   - Set your time zone to be the correct value
   - camera
   - I2C

## Python

- ```python3 --version``` - Make sure that you have Python 3 installed and the version is greater than or equal to 3.5
   - To install a particular version of Python 3 do the following. Note that if you decide to build Python from source then it will take awhile on a Raspberry Pi so devote some time to it.
      - Download the desired version from [[python.org downloads page|https://www.python.org/downloads/]]
      - Follow the instruction at [[python linux build procedure|https://docs.python.org/3.7/using/unix.html#on-linux]]

# Couchdb (Optional)
If your fopd is going to use any features that require a couchdb then following the instructions at [[Installing Couchdb on a fopd (i.e local installation)]].  Installing locally gives access to these two features:
   - Local storage of sensor data
       - data view - Add this [[view |https://github.com/ferguman/fopd/blob/carrot/docs/couchdb.view.txt]] to your couchdb.  Set the Design Document value to _design/doc and set the Index name of the view to be ```attribute_value```.
   - Replication to another couchdb (local or remote) - The assumption is that you are replicating from your local database to an existing remote database. See [[Couchdb-Replication]].

# fopd
## Installation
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
## Configuration

- Configure fopd
   - ```cd ~fopd```
   - ```source ./fopd/bin/activate```
   - ```python fopd.py -u select_system``` - This command will allow you select a system (e.g. futureag MVP or Openag Food Computer V2).  The fopd software must know which system it is expected to operate within.
   - ```python fopd.py -u create_private_key``` - This command will guide you through the creation of a private key file.  The private key is used to protect your sensitive information such as couchdb passwords.
   - ```python fopd.py -u configure``` - This command will ask you questions (e.g what device name do you want to use?) in order to configure your system as per your needs.
   - create your configuration file - TBD automate this to create a config file that allows the user to run
     in standalone mode.

# Run fopd as a Service

[[Tutorial on Systemd|https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units]]

   - ```sudo vim /lib/systemd/system/fopd.service``` - Paste in the [[sample systemd service file|https://github.com/ferguman/fopd/blob/carrot/docs/sample_fopd_systemd_file.txt]] and then edit it so the content fits your installation. Save the file when you are done editing.
   - ```sudo systemctl start fopd.service``` - To start the service manually
   - ```sudo systemctl status fopd.service``` - To view the status of the service.
   - ```sudo systemctl enable fopd.service``` - This will tell Linux to start the service at boot time.




