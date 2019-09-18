# Introduction
This page contains information on how to write configuration files (version Albatros) for fopd devices. 

Configuration files contain Python code.  

# Grammer

version
boilerplate
(NEWLINE | fopd_config_item)
(NEWLINE)*
(resource_list)

stmt: fopd_config_item | resource_list | version | boilerplate

version: version = 'albatross'

fopd_config_item: 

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
