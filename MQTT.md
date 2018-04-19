Each MVP installation can be configured to publish sensor readings.  The configuration is contained in mvp_configuration.py. See the list of configuration variables below.  Refer to mvp_configuration.py for documentation of the variables listed below.

enable_mqtt = True

mqtt_publish_sensor_readings = True

mqtt_client_id = "123e4567-e89b-12d3-a456-426655440000"

mqtt_sys_id = "123e4567-e89b-12d3-a456-426655440000"

mqtt_publish_sensor_readings = True

mqtt_url = "put URL of MQTT broker here"

mqtt_port = put port number of mqtt broker here

mqtt_username = "put username of MQTT broker account logon here"

encrypted_mqtt_password = "put AES encrypted MQTT broker account password here"

Sensor readings are published via the topic data/v1/mqtt_sys_id/
Note that a future extension is to allow any number of levels for topics that allow topic trees to be constructed from N system IDs: data/v2/mqtt_sys_id_1/mqtt_sys_id_2 ... /mqtt_sys_id_N.

The payload of sensor readings is indicated by the following example:data

{"sensor":ds18b20_1" "sensor_data":"water temperature" "value":"+22.2" "units":"celsius" "time":"2018-04-19T16:20:02.418290"}

