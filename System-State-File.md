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