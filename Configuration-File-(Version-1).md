# Introduction
This page contains information on how to write version 1 configuration files for fopd devices. Configuration files are written in Python.  

# Resources
The following resources are support:
- MQTT Client
- Local Website
- Hardware Interface
- Data Logger
- Camera Controller
- Climate Controller
- Chart Generator

# Hardware Interface
## Open Ag Arduino Board
Three lists must be specified:
- ```reading_names```
- ```openag_micro_sensor_readings```
- ```command_set```

```reading_names``` is a dictionary.  Each key name is the name of the reading (e.g. 'air_temperature') and the key value is the zero based index of the reading location within the response strings returned by the OpenAg Arduino board (TODO: put a reference to the openag firmware wiki here).

The ```openag_micro_sensor_readings``` is an array of dictionaries. Each dictionary contains the data necessary to turn a raw sensor value into an actual reading with units, location, attribute, etc.  The number of dictionaries in this array must match the number of ```reading_names```.
