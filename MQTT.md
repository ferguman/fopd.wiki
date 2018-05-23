Each MVP installation can be configured to publish sensor readings.  The configuration is contained in the installation's configuration file.  See the file python/config_default.py for details on the various MQTT settings.

Sensor readings are published via the topic data/v1/[organization_guid]/
Note that a future extension is to allow any number of levels for topics that allow topic trees to be constructed from N system IDs: data/v2/[organization_guid]/[sub_org_guid_1] ... [devices] ... [device_guid].

The payload of sensor readings is indicated by the following sample data

{"sensor":"si7021", "device_id":"c6bc257e-2d18-41f0-b9f4-d0ca1f1224df", "subject":"air", "subject_location_id":"c0b1d0dc-66a4-46da-8aec-cc308a3359a1", "attribute":"humidity", "value":"+76.0", "units":"percentage", "time":"2018-05-23T22:11:48.460049"}


