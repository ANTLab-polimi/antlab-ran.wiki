If this installation is done in a container, do not use `sudo`.

Install `git`:
```
sudo apt update
sudo apt install git
```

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

