# Pre-Requisits
   - You must have an Amazon AWS account in order to create the instance.

# Create your Amazon Instance
   - I created and Ubuntu Xenial 16.04 t2.micro instance for the purposes of this tutorial. The t2.micro is in the free tier. It comes with 1 CPU and 1 GiB of memory.  The selection of wich type of EC2 Instance is applicable to ones needs is outside the scope of this tutorial.
   - As part of the setup Amazon will ask you to select or create a key file for use to secure SSH access to your new machine.  This tutorial assumes SSH access is setup and operable.
   - SSH into your new server and run the following commands:
      - ```sudo apt-get update```
      - ```sudo apt-get upgrade```

# Install Couchdb by following the instructions at [[creating a couchdb database on an Ubuntu Server |https://www.joshmorony.com/creating-a-couchdb-database-on-an-ubuntu-server-digital-ocean/]].

# Set up your Instance network rules to allow public access to your couchdb

   - 


