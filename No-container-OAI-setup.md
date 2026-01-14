# Prerequisites
Before starting, ensure you have Ubuntu 22.04.

Before starting, if you care to use USRP radios for your deployment, make sure you have installed UHD on your host machine. However, if you plan to test the network with a simulated channel, you can skip to "Start the container creation".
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
During the installation you might be required to press enter. 

Now build OAI gNB and UE:
```
./build_oai --gNB --nrUE --ninja -w USRP --cmake-opt "-DCMAKE_C_FLAGS=-march=native -DCMAKE_CXX_FLAGS=-march=native"
```

# USRP B210 Configuration and test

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

Now copy the content of [this script](https://github.com/ANTLab-polimi/antlab-ran/blob/main/ran/configurations/b210-remotecore/run_gnb_b210.sh)
in a file named `run_gnb_b210.sh` in the folder `/openeairinterface5g`. You can do this by running the command `nano run_gnb_b210.sh`.
Finally run `chmod +x run_gnb_b210.sh`.

You are ready to test the gNB. You can start it by running `./run_gnb_b210.sh`. 