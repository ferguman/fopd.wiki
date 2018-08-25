# Prerequisites
   - You must have an Amazon AWS account in order to create the instance.

# Create your Amazon Instance
   - Create your new instance using the AWS dashboard.  Note that I created an Ubuntu Xenial 16.04 t2.micro instance for the purposes of this tutorial. The t2.micro is in the free tier. It comes with 1 CPU and 1 GiB of memory.  The question of which type of EC2 Instance is applicable to one's needs will not be dealt with here.
      - As part of the setup Amazon will ask you to select or create a key file for use to secure SSH access to your new machine.  This tutorial assumes you know how to setup and use SSH.
   - SSH into your new server and run the following commands:
      - ```sudo apt-get update```
      - ```sudo apt-get upgrade```

# Install Couchdb

   - Follow the instructions in the section named _Installing CouchDB_ at [[creating a couchdb database on an Ubuntu Server |https://www.joshmorony.com/creating-a-couchdb-database-on-an-ubuntu-server-digital-ocean/]].
      - Select "standalone" as your server installation type.
      - Select "0.0.0.0" as your interface binding. This special value tells couchdb to bind to all interfaces and thus causes the couchdb server to be open to the external world. In order to use this Couchdb server as a replication target it must be opened to the world.
      - Make sure you specify an admin user password and securely store it.

# Verify your Couchdb Installation
You can use SSH tunneling in order to browse the URLs given at the end of the above referenced instructions for installing CouchdB.
   - Setup an ssh tunnel to your Ubuntu server.  '''ssh -L5984:localhost:5984 -i [loction of your .pem file] [Public Domain Name of your AWS instance]'''

   - Browse the following url in your local machine's browser to verify your couchdb is setup ok.
      - http://localhost:5984/ should return something like:\
`couchdb	"Welcome"`\
`version	"2.2.0"`\
`git_sha	"2a16ec4"`\
`features	`\
`0	"pluggable-storage-engines"`\
`1	"scheduler"`\
`vendor`\
`name	"The Apache Software Foundation"`\

# Enable SSL access to the Couchdb Server

You will need a public DNS record for your AWS instance that is not "banned" by the Lets Encrypt service.  Specifically the amazon AWS domain ```.amazonaws.com``` is currently banned by policy by the Letsencrypt service.  NOTE: Amazon AWS may have a way of issuing SSL certs. I didn't research this but it makes sense that they would. Instead I used a public domain name that I have control of and my own DNS server to set things up.

## Open Ports for Incoming Traffic
- Open Port 80 for incoming traffic: A Lets Encrypt server will access your server as part of the certificate issuance. Do this on your AWS dashboard by editing the security group for your instance and adding the rule.
- Open Port 6984 for incoming traffic: Port 6984 is the port at which the Couchdb web interface (Fauxton) will be exposed.

## Install Lets Encrypt
Follow the steps in the following sections at [[creating a couchdb database on an Ubuntu Server |https://www.joshmorony.com/creating-a-couchdb-database-on-an-ubuntu-server-digital-ocean/]]:

- _Create an SSL Certificate with Let’s Encrypt/Certbot_
- _Set up the Certificate in CouchDB_

After you are done following the instructions at the above two sections then run ```sudo chown -R couchdb:couchdb /opt/couchdb/letsencrypt/```. This associates all the Lets Encrypt files with the user couchdb and the group couchdb.

# Verify Public Access to Fauxton
Verify that you can access Fauxton via it's public URL e.g. https://[Public Domain Name of your AWS Instance]:6984/_utils/

# Next Steps
- Lock down your Couchdb installation by checking that a database admin account has been created.
- Use your database as a [[replication target|MVP Replication]] for your mvp systems



