This wiki page will guide you through preparing an Ubuntu machine to host RAN nodes. These instructions are tested for Ubuntu 22.04.

# NAS Mount for LXC Image retrieval

Install the required packages:
```
sudo apt update
sudo apt install nfs-common
sudo apt install autofs
```

If it does not exist, create the `/nas` folder:
```
sudo mkdir -p /nas
```

Now configure `autofs` to automatically mount the NAS folder containing the RAN images.
Add a line containing `/nas /etc/auto.nfs --ghost` in `/etc/auto.master`. You can do this with the following command:
```
sudo sh -c 'echo "/nas /etc/auto.nfs --ghost" >> /etc/auto.master'
```