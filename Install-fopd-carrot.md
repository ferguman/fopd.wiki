# Pre-requisites

You must have a fopd compatible device.

# Raspbian
- [[Install Raspbian]]
- [[Harden your Raspberry]]
- ```sudo raspi-config``` - This invokes the rasperberry pi configuration program.  Browse around and set things to you liking.  For use as a food computer be sure to enable the following interfaces:
   - Set your time zone to be the correct value
   - camera
   - I2C
- ```sudo apt-get install fswebcam``` - Install fswebcam. fopd uses fswebcam to control the camera. If your system does not have a camera then you don't need to run this command.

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

- Create a configuration that matches your grow system
   - ```cd ~fopd```
   - ```source ./fopd/bin/activate```
   - ```python fopd.py -u create_private_key``` - This command will guide you through the creation of a private key and a file to keep it in.  The private key is used to protect your sensitive information such as couchdb passwords. 
   - ```python fopd.py -u create_system``` - This command will allow you to select a system (e.g. fc1 or MVP).  The fopd software must know which system it is expected to operate. In addition it will ask you for cloud resource information and identifying information for the components of your food computer (e.g. the id of the camera).  If you plan to run your food computer with no cloud connection than select "auto" when that is an option or fill in placeholder information (e.g. "none") when you aren't sure what to supply.

- Edit your config.py file (custom grow environments only)

If you selected a fc1, fc2, or MVP when you ran the ```python fopd.py -u create_system``` command above then you do not need to do this step.  If you are running a custom grow system or you want to enable and use cloud connectivity then you must edit the config.py file to specify the requisite data. 
# Run your food computer

## Start your food computer at a command prompt.

   - ```source fopd/bin/activate```
   - ```python fopd.py```
(Note: see the section named "Run fopd as a Service" below for instructions on how to install your food computer as a Systemd service)

## Observe your food computer crops

Note that the carrot version of the fopd web server has two functions: images and charts.  You must therefore have enabled the necessary functionary via the configuration file (such as mqtt and couchdb settings) in order for the underlying data to be available to the web server.

   - Open a new terminal on your food computer   
   - ```cd ~/fopd/logs && tail -F fopd.log``` - Open the log file and track it.

   - Open a web browser on your food computer and goto ```http://127.0.0.1:5000/``` - You will see the food computer local web.

![fopd local web interface](https://github.com/ferguman/fopd/blob/carrot/docs/fopd_local_web_screenshot.png)

# Run fopd as a Service

[[Tutorial on Systemd|https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units]]

   - ```sudo vim /lib/systemd/system/fopd.service``` - Paste in the [[sample systemd service file|https://github.com/ferguman/fopd/blob/carrot/docs/sample_fopd_systemd_file.txt]] and then edit it so the content fits your installation. Save the file when you are done editing.
   - ```sudo systemctl start fopd.service``` - To start the service manually
   - ```sudo systemctl status fopd.service``` - To view the status of the service.
   - ```sudo systemctl enable fopd.service``` - This will tell Linux to start the service at boot time.




