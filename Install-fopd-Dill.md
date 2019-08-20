# Introduction

This page assumes you have a new mender version of fopd installed on your Raspberry pi and it has successfully booted.

# Access you fopd for the first time

   - Join the fopd Wi-Fi Hotspot - The Mender image is pre-configured as a hotspot named fopd.  From a Wi-Fi client (e.g. your laptop) search the available Wi-Fi servers and join the one named ```fopd```.  The password is TODO:put the password here.

   - ```ssh fopd.local``` - After you join the fopd Wi-Fi hotspot then ssh to the fopd.  The password is ```raspbian```

# Initial Configuration

   - Change the name of your fopd
      - ```vim 
   