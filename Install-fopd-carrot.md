# Prerequisites

## Python Packages

- Make sure that you have Python 3 installed and the version is greater than or equal to 3.5
   - To install a particular version of Python 3 do the following. Note that if you decide to build Python from source then it will take awhile on a Raspberry Pi so devote some time to it.
      - Download the desired version from [[python.org downloads page|https://www.python.org/downloads/]]
      - Follow the instruction at [[python linux build procedure|https://docs.python.org/3.7/using/unix.html#on-linux]]

- Setup a python virtual environment for your local instance of fopd.
   - ```cd ./fopd```
   - ```python3 -m venv venv```

- Install the requisite Python packages
   - ```cd ~/fopd```
   - ```source ./venv/bin/activate```
   - ```pip install -r requirements.txt```

- Setup couchdb replication
see [[Couchdb Replication]]
