# Introduction

Setup a cloud server and your fopd device:
- Setup a cloud server as an SSH tunneling point.  
- Setup the fopd device to automatically create and maintain an ssh connection to the cloud server.  

To connect to your fopd device from your laptop:
- Open an ssh tunnel connection to the cloud server that binds a port on your laptop to the fopd device ssh connection port.
- Open an ssh connection to the local port that was bound to the fopd tunnel port.

See [[SSH Remote Access | https://phillip.dornauer.cc/unix/iot/2019/04/12/set-up-ssh-tunnel-server.html]]