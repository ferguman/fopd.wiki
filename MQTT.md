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

The payload of sensor readings is indicated by the following sample data

{"sensor":"si7021", "device_id":"c6ve937e-2v18-rtfg-b9f4-d1cb1h1224df", "subject":"air", "subject_location_id":"frtd0dc-66a4-45fa-8aec-ccyh5673359a1", "attribute":"temperature", "value":"+21.5", "units":"celsius", "time":"2018-05-07T15:40:17.914586"}


