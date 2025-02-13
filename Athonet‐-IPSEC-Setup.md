# Instructions for Ubuntu 22.04
For it to work successfully, install the ipsec within the container that has an address within the granted ipv4 lan

To change lxc containers subnet addresses, check [lxc commands](https://github.com/ANTLab-polimi/antlab-ran/wiki/LXC-useful-commands)

1. Install Strongswan client `sudo apt update && sudo apt install strongswan`
2. Copy ipsec.conf and ipsec.secrets in `/etc/`
3. Enable strongswan's service `sudo systemctl enable strongswan-started`
4. Restart ipsec `sudo ipsec restart`
5. Verify `sudo ipsec status`
5. If `sudo ipsec status` doesn't show anything, check with: `tail -f syslog ` or `tail -f syslog | grep charon`

# Check AMF reachability
1. open a terminal and `sudo tcpdump -n host AMF-ip`
2. open another terminal and type `ping AMF-ip`.

You should see that traffic is exchanged in both directions.

# Configure gNB
Be sure to include in your configuration file:
`// Tracking area code, 0x0000 and 0xfffe are reserved values
    tracking_area_code  =  1;
    plmn_list = ({ mcc = 001; mnc = 01; mnc_length = 2; snssaiList = ({ sst = 1; sd = 0x000017; }) }); # athonet`
