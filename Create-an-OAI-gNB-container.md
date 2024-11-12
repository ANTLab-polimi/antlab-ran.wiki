Before starting, make sure you have followed the instructions in [[RAN-Machines-Prep]].

Create a new container with Ubuntu 22.04, we will call it `oai-gnb`:
```
lxc init ubuntu:22.04 oai-gnb
```

Set container privileges:
```
lxc config set oai-gnb security.privileged true
```

Configure the usb passthrough in order to use the USRP B210 in the container:
```
sudo lxc config device add oai-gnb usrp usb vendorid=2500 productid=0020
```

Start the container and attach a terminal:
```
lxc start oai-gnb
lxc shell oai-gnb
```

Now follow the instructions [[Install OAI gNB]].