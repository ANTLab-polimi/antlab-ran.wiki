If this installation is done in a container, do not use `sudo`.

# Prerequisites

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
Now substitute the IP addresses in these lines
```
GNB_IPV4_ADDRESS_FOR_NG_AMF              = "10.79.5.157/24";
GNB_IPV4_ADDRESS_FOR_NGU                 = "10.79.5.157/24";
```
with the IP that you have just found. Leave the `\24` as it is. 

Now copy the content of [this script](https://github.com/ANTLab-polimi/antlab-ran/blob/main/ran/configurations/b210-remotecore/run_gnb_b210.sh)
in a file named `run_gnb_b210.sh` in the folder `/openeairinterface5g`. You can do this by running the command `nano run_gnb_b210.sh`.
Finally run `chmod +x run_gnb_b210.sh`.

You are ready to test the gNB. You can start it by running `./run_gnb_b210.sh`. 