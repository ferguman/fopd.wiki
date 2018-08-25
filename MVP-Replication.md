# Introduction
Notes on replicating your MVP's couchdb.

# Via Fauxton
Using Fauxton one can trigger a replication. Note the following before you attempt your first replication:
   - You will need a user setup on both the source db (i.e your MVP Couchdb installation) as well as target destinations.
      - The user on your source must be an admin of the MVP database.  You can use the admin user for this purpose but be sure to assign the admin user to your MVP database as an admin.  You do this by accessing the ```Permissions``` tab for the MVP database in Fauxton.
      - The user on the target must be an admin of the target database.  The MVP needs to know the username/password of this user in order to do a replication so it makes sense to create a user per MVP. If this is done then no MVP will have access to any other MVP's replicated database which is probably what is wanted.
   - The replication can be selected to be _One Time_ or _Continuous_. 

# Via the Replicator Database
TBD: See [[Couchd DB docs|http://guide.couchdb.org/draft/replication.html]] for more details. 

# MVP Integration
TBD