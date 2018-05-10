Assumptions:

- The target hardware is a [MVP II](https://github.com/webbhm/OpenAg-MVP-II) compatible system.
- The blossom version of the code is being installed 

What you need:

- An SD card
- This install was done using OS X to create the SD card for the mvp system.

Get Raspbian

- Download [raspbian](https://www.raspberrypi.org/downloads/raspbian/)

Burn Raspbian to your SD Card
DANGER - if you perform some of these commands incorrectly you could wipe your OS X installation. Only proceed
if you are comfortable with the commands involved.

- Open a command shell in OS X.
- run: [code]diskutil list[/code]. You will see a list of the connected drives. See the sample image below.  Take note of the "names" in the list such as /dev/disk0.
- insert your SD card into your computer's SD card reader.
- run: [code]diskutil list[/code] again. Check the resulting listing.  There should be a new drive name (something like "/dev/disk3") that was not present the first time that you ran diskutil. This new drive is your SD cards drive name. Make sure that you use it in place of the text [your_drive_name] in the instructions that folow.

