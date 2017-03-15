This repo includes Apache Directory Studio, RoboMongo, and Valentina Studio in containers.  To make these containers function properly you must install X11 server and enable X11Forwarding in your ssh config.

### Linux Workstation

good news. you already have X11 installed. 

edit /etc/ssh/ssh_config look for this line
```
#   ForwardX11 no
```
change it to this
```
ForwardX11 yes
```
add ip address to list of allowed remotes for xhost
```
xhost + $(ifconfig en0 | grep inet | awk '$1=="inet" {print $2}')
```

### OSX Workstation

install xQuartz https://www.xquartz.org/

edit /etc/ssh/sshd_config look for this line
```
#X11Forwarding no
```
change it to this
```
X11Forwarding yes
```
add ip address to list of allowed remotes for xhost
```
xhost + $(ifconfig en0 | grep inet | awk '$1=="inet" {print $2}')
```

### Windows Workstation

install xMing https://sourceforge.net/projects/xming/

<needs completed>


