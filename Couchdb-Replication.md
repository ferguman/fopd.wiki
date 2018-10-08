# Introduction
Notes on replicating your fopd's couchdb document store.

# Via Fauxton
Using Fauxton one can trigger a replication. Note the following before you attempt your first replication:

- You will need a user setup on both the source db (i.e your fopd Couchdb installation) as well as target destinations.
  - The user on your source must be an admin of the fopd database.  You can use the admin user for this purpose but be sure to assign the admin user to your dopd database as an admin.  You do this by accessing the ```Permissions``` tab for the fopd database in Fauxton.
  - The user on the target must be an admin of the target database.  The fopd needs to know the username/password of this user in order to do a replication so it makes sense to create a user per fopd. If this is done then no fopd will have access to any other fopd's replicated database which is probably what is wanted.

- The replication can be selected to be _One Time_ or _Continuous_. 

To create a new replication via Fauxton click on the replication logo in the lefthand toolbar and then click on the New Replication button.  

- Select Username and Password for the authentication method.  This will cause the interface to display text boxes for capturing the username and password.  This date will be stored in the Authorization key of the _replication database record.

# Via the _replicator Database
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

# Security Considerations
The username and password for both the target and the source are stored (base64 encoded) in the ```Authorization``` property of the replication document. This means that if the couchdb is compromised the attacker has access to the credentials.

# fopd Integration

Currently there is no couchdb replication functionality in the fopd codebase.  Instead one must setup replication manually by either using Fauxton on the fopd device (which is assumed to be the source server) or on the target replication server (which would typically be a cloud based device such as a Digital Ocean server running couchdb).  One could also use Curl at the command prompt to put replication documents into the _replication db on either the target or the source.
TBD