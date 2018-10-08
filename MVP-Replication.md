# Introduction
Notes on replicating your MVP's couchdb.

# Via Fauxton
Using Fauxton one can trigger a replication. Note the following before you attempt your first replication:

- You will need a user setup on both the source db (i.e your MVP Couchdb installation) as well as target destinations.
      - The user on your source must be an admin of the MVP database.  You can use the admin user for this purpose but be sure to assign the admin user to your MVP database as an admin.  You do this by accessing the ```Permissions``` tab for the MVP database in Fauxton.
      - The user on the target must be an admin of the target database.  The MVP needs to know the username/password of this user in order to do a replication so it makes sense to create a user per MVP. If this is done then no MVP will have access to any other MVP's replicated database which is probably what is wanted.

- The replication can be selected to be _One Time_ or _Continuous_. 


To create a new replication via Fauxton click on the replication logo in the lefthand toolbar and then click on the New Replication button.  
- Select Username and Password for the authentication method.  This will cause the interface to display text boxes for capturing the username and password.  This date will be stored in the Authorization key of the _replication datbase record.

# Via the Replicator Database
When you create a replication using the Fauxton user interface a record is created in the ```_replication``` database.  You can bypass the Fauxton interface and ```PUT``` replication documents into the ```_replication``` database directly.  See [[Couchd DB docs|http://guide.couchdb.org/draft/replication.html]] for more details.

The replication documents look like the following:
```
{
  "_id": "6506faab04ad537dba8d2353610537f6",
  "_rev": "7-063b641f63a4d97987b2b3dfe8cd846c",
  "user_ctx": {
    "name": "admin",
    "roles": [
      "_admin",
      "_reader",
      "_writer"
    ]
  },
  "source": {
    "url": "http://localhost:5984/local_coffee_cam_db",
    "headers": {
      "Authorization": "Basic p5T8eqYkQzqYmX2KppLTBA3hvP2rd096sa=="
    }
  },
  "target": {
    "url": "https://viper.coffee.com:6984/coffee_cam_db_scranton_copy",
    "headers": {
      "Authorization": "Basic p5T8eqYkQzqYmX2KppLTBA3hvP2rd096sa=="
    }
  },
  "create_target": false,
  "continuous": true,
  "owner": "admin"
}
``` 

# MVP Integration
TBD