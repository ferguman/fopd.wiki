# Pre-Requisits
   - You must have an Amazon AWS account in order to create the instance.

# Create your Amazon Instance
   - I created and Ubuntu Xenial 16.04 t2.micro instance for the purposes of this tutorial. The t2.micro is in the free tier. It comes with 1 CPU and 1 GiB of memory.  The selection of wich type of EC2 Instance is applicable to ones needs is outside the scope of this tutorial.
   - As part of the setup Amazon will ask you to select or create a key file for use to secure SSH access to your new machine.  This tutorial assumes SSH access is setup and operable.
   - SSH into your new server and run the following commands:
      - ```sudo apt-get update```
      - ```sudo apt-get upgrade```

# Install Couchdb

   - Follow the instructions in the section named Installing CouchDB at [[creating a couchdb database on an Ubuntu Server |https://www.joshmorony.com/creating-a-couchdb-database-on-an-ubuntu-server-digital-ocean/]].
      - Select "standalone" as your server installation type.
      - Select "0.0.0.0" as your interface binding. This special value tells couchdb to bind to all interfaces and thus causes the couchdb server to be open to the external world. In order to use this Couchdb server as a replication target it must be opened to the world.
      - Make sure you specify an admin user password and securely store it.

# Verify your Couchdb Installation
You may have to use SSH tunneling in order to run browse the URLs given at the end of the named Installing CouchdB.
   - Setup an ssh tunnel to your Ubuntu server.  '''ssh -L5984:localhost:5984 -i [loction of your .pem file] [public ip address of your AWS instance]'''

   - Browse following url in your local machine's browser to verify your couchdb is setup ok.
      - http://localhost:5984/ should return something like:\
`couchdb	"Welcome"`\
`version	"2.2.0"`\
`git_sha	"2a16ec4"`\
`features	`\
`0	"pluggable-storage-engines"`\
`1	"scheduler"`\
`vendor`\
`name	"The Apache Software Foundation"`\

# Install the Lets Encrypt Software

- ```sudo apt-get update```
- ```sudo apt-get install software-properties-common```
- ```sudo add-apt-repository ppa:certbot/certbot```
- ```sudo apt-get update```
- ```sudo apt-get install python-certbot-apache```

# Create a rule to allow the Lets Encrypt Server to hit your public IP address:


# Create your SSL certificate for the couchdb server
- ```sudo mkdir /opt/couchdb/letsencrypt```
- 
# Set up your Instance network rules to allow public access to your couchdb

   - 


