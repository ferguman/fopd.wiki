# Introduction
The fopd configuration file is a python code file that the fopd program reads when it starts.  The fopd program configures itself based upon the contents in this file.

# Examples

# Controllers
Your fopd can run one or more controllers.  The controllers that compose your fopd instance are called out at the bottom of the config file. See the example below. Each controller is a dictionary that is referenced in the
resources list.

```
# ########## System i.e. a collection of Resources
system = {'name': device_name, 'device_id': device_id,
          'resources':[lws, dl, hc, cam, cc, wc]}
```

## Camera Controller
```
# ######### Camera Controller #########
fopcw_upload_url = None 
camera_device_id = 'cd701342-101b-456f-b832-f19880cda982'  

cam = {'imp':'python.camera_controller', 'enabled': True, 'daemon':False,
       'args':{'name':'camera','enable':True, 'log_level':INFO, 'pose_on_cmd':"hc.cmd('cp', 'on')",
               'pose_off_cmd':"hc.cmd('cp', 'off')", 'take_an_average':True,
               'delete_args':{'max_day_age': 2},
               'subscribers':({'sub':'LocalWebServer', 
                               'args':{'name':'local_website','frequency':r'08\d\d',
                                       'take_picture_on_start':True}},
                            )}}
```

# Grammer

configuration file:
```
version = 'albatross'
from logging import DEBUG, INFO, WARNING, ERROR, CRITICAL
fopd_config
resource_declarations
system = {'name': device_name, 'device_id': device_id, 'resources':[resource_list]}
```
fopd_config: 
```
device
(organization){0:1}
couchdb
(jwt){0:1}
(mqtt){0:1}
```

resource_declarations
```
local_web
(resource)*
```

resource: 

```



resource_list: '' | resource_name (, resource_name)*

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
