TODO: Document the grammer of the system state file here.

```
{
   "pending_initialization": [
      {"cmd":"set_wifi_mode", "args":{"mode":"hotspot", "reset_after":false}},
      {"cmd":"create_private_key", "args":{"mode":"auto", "over_write":true, "reset_after":true}},
      {"cmd":"reset_couchdb_passwords", "args":{"reset_after":false}}
   ]
}
```

# Initialization Commands

## Resize Data Drive
Resize a file system.  Only valid for ext4 file systems.

```{"cmd":"resize_filesystem", "args":{"device_name":[device_name], "reset_after":[boolean]}```

- [device_name] - The name of the device that contains the filesystem.

Example use: Expand the /data file system (on a Mender image) to use all of the available space of the partition on which it resides.