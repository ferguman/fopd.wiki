# Introduction

- Setup a cloud server as an SSH tunneling point.  
- Setup the fopd device to automatically connect and maintain a connection to this cloud server.  
- Connect to the fopd device from your laptop by creating an ssh tunnel on the cloud server that binds a port on your local server to the fopd device tunnel port on the cloud server.
- Connect to from your laptop to your fopd device by creating an ssh connection to the local port that was bound to the fopd tunnel port.

See [[SSH Remote Access | https://phillip.dornauer.cc/unix/iot/2019/04/12/set-up-ssh-tunnel-server.html]]