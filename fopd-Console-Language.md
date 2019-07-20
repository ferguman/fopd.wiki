#TODO: document the fopd console language.

# fopd console

To access the fopd console locally:
```sudo systemctl``` stop fopd - You must stop the fopd service.
```cd fopd```
```source ./bin/activate``` - enter a Python environment```

# Help commands

Type ```sys.help()``` to see a list of all the available help commands.

Each available resource has a help command. To see a listing of available resources enter ```sys.dir```.  The example output below shows the typical output of the ```sys.dir()``` command.

```
    name: flask, implementation -> web.flask_app
    name: mqtt, implementation -> python.mqtt_client
    name: mc, implementation -> python.openag_micro
    name: data_logger, implementation -> python.data_logger
    name: camera, implementation -> python.camera_controller
    name: cc, implementation -> python.climate_controller
    name: wc, implementation -> python.web_chart_controller
```

Once you know the resource names you can access the resource specific help. For example based upon the listing shown above you can type ```wc.help()``` which give output such as that below:

```
mc.help()                            - Displays this help page.
mc.cmd('camera_pose' | 'cp', action) - if action = 'on' then Actuate the grow chamber lights for a picture,
                                     - if action = 'off' then return the grow lights to the current state
mc.cmd('on':'off', target)           - Turn an actuator on or off. Targets:
                                       Run mc.cmd('st') to see the possible values for the target argument
mc.cmd('show_targets'|'st')          - Show all the available target values
mc.get(value_name)                   - Get value such as air temperature.
                                       The following value names are recognized:
                                       humidity, air_temp, TBD add other available options to this help message.
mc.mc_cmd(mc_cmd_str)               - Micro-controller command.  Try mc.uc_cmd('(help)') to get started.
                                       mc_cmd_str is specified as a string -> mc.mc_cmd("(help)") or mc.mc_cmd('(help)')
                                       Embed quotes (") by using the \ character -> mc.mc_cmd("(c 'co2 'ser \"Z\")")
mc.state()                           - Show sensor readings and actuator state.
mc['sensor_readings'][index]         - Returns the sensor reading referenced by index.
                                       0: air humidity
                                       1: air temperature
```