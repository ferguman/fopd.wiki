# fopd Roadmap

# Releases
## dill
- Ability to access the fopd via a built-in hotspot for the purpose of setting the local WIFI credentials. Also force the reset of the local hotspot credentials.
- add remote system setup.  Will automatically install the correct system json into the config file.
- add fopd cloud (mender) .img to repository and instructions on how to install
- add non-mender image to the repository (boots with fopd wifi and has webcinterface to adding to a user's local wifi). User can also just plug it in and turn off the fopd wifi.

## carrot
- 11/?/2018 - current release

## blossom
- NO LONGER SUPPORTED 

## A fopd system may contain Stages 1, 2, or 3 of the following IOT stages:

* Stage 1: Sensors and Actuators
* Stage 2: Data Acquisition and Transmission
* Stage 3: Edge Devices
* Stage 4: Data Center/ Cloud

## Standards - we will have to tap people to write these standards.

* fopd Brain - need to document the required functionality of the brain that was conceived by Ian and Peter.  This will be a standard that is vendor and technology agnostic.  Defines the minimal brain environment.
* Stage 2 database standard - what is required from local database
* Stage 3 database standard - what is required from the cloud database

## Projects

*  - Add MQTT functionality
* SLSC - Use this as a test base for the development of the standards. 
* MVP in Schools - Need to develop a cloud db for MVP where people can register their MVP and then control/analyze/collaborate their non-profit MVP installation.
* Cloud experiment - USF will create a reference stack for stage 1, 2, 3, and 4.
* Next gen MVP - Does MarsFarm want group support for the next generation MVP?
* GUI interface for setting persistent variables (could be local)
* Add a pump for when have to be away for a while and need to refill the reservoir.
* Light control for controllable LEDs




