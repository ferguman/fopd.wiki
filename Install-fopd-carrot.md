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
   - Replication to another couchdb (local or remote) - The assumption is that you are replicating from your local database to an existing remote database.
      - You will need a couchdb username/password for the remote database. This couchdb user will need admin access to the remote database that you are replicating.
      - You will need a couchdb username/password for the local database. This couchdb user will need admin access to the local database.
      - You will need the URL of the remote database.  It will look like: ```https://fop4.urbanspacefarms.com:6984/[name of remote database goes here]/```.  This assumes you are using https to replicate.
      - Once you have the above information then use the Fauxton interface to create a replication job on your local server.  Set the job to be continuous.

# fopd
- Use git to clone the fopd code:
   - ```cd ~```
   - ```git clone -b carrot https://github.com/ferguman/fopd```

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



