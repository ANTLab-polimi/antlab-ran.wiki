# Prerequisites
Before starting, make sure you have followed the instructions in [[RAN-Machines-Prep]].

Before starting, if you care to use USRP radios for your deployment, make sure you have installed uhd on your host machine. However, if you plan to test the network with a simulated channel, you can skip to "Start the container creation".
If your host machine is Ubuntu 22.04, the following command will allow you to install the package: 
```
sudo apt-get install libuhd-dev uhd-host
```
If your host machine is running another OS, you can refer to this page: [ettus](https://files.ettus.com/manual/page_install.html).

Download USRP images by running the following script:
```
sudo /usr/lib/uhd/utils/uhd_images_downloader.py
```
And check whether your machine sees the USRP radios. At the same time, the machine will load the image onto the radio so that the container can use it. Run this command each time you plug the radio before entering the container:
```
uhd_find_devices
```
The expected output should include the details of each radio connected to the machine.


# Start the container creation
Create a new container with Ubuntu 22.04, we will call it `oai-gnb`:
```
lxc init ubuntu:22.04 oai-gnb
```

Set container privileges:
```
lxc config set oai-gnb security.privileged true
```

# Configure the usb passthrough in order to use the USRP B210 in the container:
```
sudo lxc config device add oai-gnb usrp usb vendorid=2500 productid=0020
```

# Add a new interface to the container with an IP from the host's DHCP

First, find the name of the host interface that is connected to the department's LAN. To do this, tun the command `ip a`. 
Here is an example of what you might get:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether d0:ad:08:59:2a:6d brd ff:ff:ff:ff:ff:ff
    altname enp3s0f0
    inet 10.79.5.205/23 brd 10.79.5.255 scope global dynamic noprefixroute eno1
       valid_lft 13072sec preferred_lft 13072sec
    inet6 fe80::87e6:1f2c:92d9:a6da/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
3: enp65s0f0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 64:9d:99:b2:21:b2 brd ff:ff:ff:ff:ff:ff
4: enp65s0f1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 64:9d:99:b2:21:b3 brd ff:ff:ff:ff:ff:ff
5: enp193s0f0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 64:9d:99:b2:21:fa brd ff:ff:ff:ff:ff:ff
6: enp193s0f1: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000
    link/ether 64:9d:99:b2:21:fb brd ff:ff:ff:ff:ff:ff
```
`eno1` has an internal IP and that is the name of the interface we will use next. 

Now run the following command (making sure to change `eno1` with the actual name of the interface.):
```
lxc config device add oai-gnb eth1 nic nictype=macvlan parent=eno1
```

You may need to assign a specific subnet to your container list. (Skip this step if not needed. Continue at **Start the container and attach a terminal**)

First thing, we need to identify the name of the lxc-subnet that we want to modify. To list all of them, run `lxc network list`. Here below is an example of what you might get:
```
+----------+----------+---------+----------------+--------------------------+-------------+---------+---------+
|   NAME   |   TYPE   | MANAGED |      IPV4      |           IPV6           | DESCRIPTION | USED BY |  STATE  |
+----------+----------+---------+----------------+--------------------------+-------------+---------+---------+
| enp114s0 | physical | NO      |                |                          |             | 2       |         |
+----------+----------+---------+----------------+--------------------------+-------------+---------+---------+
| lxdbr0   | bridge   | YES     | 10.128.17.1/24 | fd42:d515:2b6:b214::1/64 |             | 5       | CREATED |
+----------+----------+---------+----------------+--------------------------+-------------+---------+---------+
| wlo1     | physical | NO      |                |                          |             | 0       |         |
+----------+----------+---------+----------------+--------------------------+-------------+---------+---------+
```
We can only change non-physical interfaces. In this case, the name of the interface of the subnet that we want to modify is `lxdbr0`. Identify yours, change `lxdbr0` with the name of your interface, and type: `lxc network edit lxdbr0`. It will pop up a configuration file. Change the fields `ipv4.address` or `ipv6.address` as needed. Save and exit, type `Ctrl+X`, then `Y`. To check whether the lxc subnet has been modified successfully, run again `lxc network list`.

To adjourn the addresses of the lxc containers that use this interface, you may need to restart them: `lxc restart container-name`

**Start the container and attach a terminal**:
```
lxc start oai-gnb
lxc shell oai-gnb
```

You are now inside the container, check if the eth1 interface has an IP by running `ip a`. If no IP has been assigned, run `dhclient eth1`.

Now follow the instructions [[Install, configure and test OAI gNB and UE]]