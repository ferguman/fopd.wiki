# Introduction

The installation of mvp blossom assumes that you have a Raspberry PI running Raspbian.  The following two pages cover installing Raspbian and making security related changes:

[[Install Raspbian]]<br>
[[Harden your Raspberry]]<br>

# Install blossom

## Hardware Configuration

Use the raspi-config command line configuration editor tool to enable I2C and 1-Wire on your PI. Detailed instructions are given below but you may find it easier just to run the ```sudo raspi-config``` command and then poke around on your own to get the job done. In other words it's self explanatory.

- Connect to your pi via ssh
- ```sudo raspi-config``` - this command will open the configuration editor. See screen shot below (TBD - need screen shot). Use your arrow keys and the tab button to navigate in this editor.
-- select ```5 Interfacing Options``` and then press your Return (aka Enter) key.
-- select ```P5 I2C`` and then press Return.
-- select ```yes``` and then press Return. At this point you should see a screen that says something like ```The ARM I2C interface is enabled```.
-- select ```ok``` and hit return at the above referenced dialog box. You should be taken back to the top level menu.
-- select ```5 Interfacing Options``` and then press your Return (aka Enter) key.
-- select ```P7 1-Wire``` and then press Return.
-- select ```yes``` and then press Return. At this point you should see a screen that says something like ```The one-wire interface is enabled```. Press return to close this dialog.
-- select ```<Finish>``` and press Return to exit the configuration editor.







