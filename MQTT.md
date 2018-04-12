Each MVP installation can be configured to publish sensor readings.  The configuration is contained in mvp_configuration.py. See the snippet below:

mqtt_client_id = "123e4567-e89b-12d3-a456-426655440000"
mqtt_sys_id = "123e4567-e89b-12d3-a456-426655440000"
mqtt_publish_sensor_readings = True

Sensor readings are published via the topic sensor_reading/mqtt_sys_id/
Note that a future extension is to allow any number of levels for topics that allow topic trees to be constructed from N system IDs: sensor_reading/mqtt_sys_id_1/mqtt_sys_id_2 ... /mqtt_sys_id_N.

The payload of sensor readings is indicated by the following example:

{ "name":"water temperature" "status":"success" "value":"23.8" "units":"Celsius" "time":"}

