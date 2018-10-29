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
   - Follow the instructions at [[Couchdb Installation | http://docs.couchdb.org/en/2.1.2/install/unix.html]]

- Setup couchdb replication
see [[Couchdb Replication]]
