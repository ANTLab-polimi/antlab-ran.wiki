N.B. This wiki is just for Radio Access Network (RAN) installation. For Core Network (CN) installation, refer to your favourite CN provider.

# RAN Prerequisites
Before starting, ensure you have Ubuntu 22.04.

Before starting, if you care to use USRP radios for your deployment, make sure you have installed UHD on your host machine. However, if you plan to test the network with a simulated channel, you can skip to "OAI Prerequisites".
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

# OAI Prerequisites

Install `git`:
```
sudo apt update
sudo apt install git
```

# Install and build

Clone OAI's repo: 
```
git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
```

Install OAI's dependencies, including UHD:
```
cd openairinterface5g/cmake_targets/
./build_oai -I -w USRP
```
During the installation, you might be required to press Enter. 
If you see any ERROR messages during the installation, do not ignore them. Try to solve them before it is too late. On the contrary, you can ignore the WARNING messages.

Now build OAI gNB and UE:
```
./build_oai --gNB --nrUE --ninja -w USRP --cmake-opt "-DCMAKE_C_FLAGS=-march=native -DCMAKE_CXX_FLAGS=-march=native"
```

# Configuration and Test 

For the RAN to work properly with the USRP, we need to create a proper configuration file that ensures that the parameters set, are within the USRP capabilities. Choose your USRP model, and start from there.

### B210

Copy the content of this [configuration file](https://github.com/ANTLab-polimi/antlab-ran/blob/main/ran/configurations/b210-remotecore/gnb_b210.conf) in a new file called `gnb_b210.conf` in the folder `openairinterface5g/`. You can do this by running the command `nano gnb_b210.conf`.

Then find the IP address of the interface `eth1` by running this command:
```
ip -4 addr show eth1 | grep -oP '(?<=inet\s)\d+(\.\d+){3}'
```

Open the configuration file:
```
nano gnb_b210.conf
```
and search for `amf`: press `ctrl+w`, type amf and enter. 
Now substitute the IP addresses in these lines with your AMF address. Check yours before advancing, for us it would be:
```
GNB_IPV4_ADDRESS_FOR_NG_AMF              = "10.79.5.157/24";
GNB_IPV4_ADDRESS_FOR_NGU                 = "10.79.5.157/24";
```
with the IP that you have just found. Leave the `\24` as it is. 

Now copy the content of [this script](https://github.com/ANTLab-polimi/antlab-ran/blob/main/ran/configurations/b210-remotecore/run_gnb.sh)
in a file named `run_gnb_b210.sh` in the folder `/openeairinterface5g`. You can do this by running the command `nano run_gnb_b210.sh`.
Finally run `chmod +x run_gnb.sh`.

### X310

Copy the content of this [configuration file](https://gitlab.eurecom.fr/oai/openairinterface5g/-/blob/develop/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.band78.sa.fr1.106PRB.2x2.usrpn310.conf?ref_type=heads) in a new file called `gnb_x310.conf` in the folder `openairinterface5g/`. You can do this by running the command `nano gnb_x310.conf`.

Then find the IP address of the USRP interface, called mgmt_addr, by running the following command:
```
uhd_find_devices
```
Write this address somewhere, because you will need it later. For the purpose of the wiki, let's call it my.usrp.ip.addr 

Open the configuration file:
```
nano gnb_x310.conf
```
and search for `RUs`: press `ctrl+w`, type rus and enter. 

Now substitute the sdr_addrs address in these lines with your USRP mgmt_addr IP address:
```
sdr_addrs = "addr=my.usrp.ip.addr, clock_source=internal,time_source=internal";
```
You can decide whether to use one or two IP addresses, depending on the data load you need to exchange between your USRP and the rest of the RAN. For ease of deployment, let's use only one for now.

To attach the gNB to the CN, now search for `amf`: press `ctrl+w`, type amf and enter. 
Now substitute the IP addresses in these lines with your AMF address. Check yours before advancing, for us it would be:
```
GNB_IPV4_ADDRESS_FOR_NG_AMF              = "10.79.5.157/24";
GNB_IPV4_ADDRESS_FOR_NGU                 = "10.79.5.157/24";
```
with the IP that you have just found. Leave the `\24` as it is. 

Now copy the content of this script:
```
#!/bin/bash

cd cmake_targets/ran_build/build
sudo ./nr-softmodem -O ../../../gnb_x310.conf --gNBs.[0].min_rxtxtime 6 --sa
```
in a file named `run_gnb.sh` in the folder `/openeairinterface5g`. You can do this by running the command `nano run_gnb.sh`.
Finally, run `chmod +x run_gnb.sh`.




# Run

You are ready to test the gNB. 
You can start it by running `./run_gnb.sh`. 