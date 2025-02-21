# Instructions for Ubuntu 22.04
For it to work successfully, install the ipsec within the container that has an address within the granted ipv4 lan

To change lxc containers subnet addresses, check [lxc commands](https://github.com/ANTLab-polimi/antlab-ran/wiki/LXC-useful-commands)

1. Install Strongswan client `sudo apt update && sudo apt install strongswan`
2. Copy ipsec.conf and ipsec.secrets in `/etc/`
3. Enable strongswan's service `sudo systemctl enable strongswan-started`
4. Restart ipsec `sudo ipsec restart`
5. Verify `sudo ipsec status`
5. If `sudo ipsec status` doesn't show anything, check with: `tail -f /var/log/syslog ` or `tail -f /var/log/syslog | grep charon`

Useful bib: [IPSec within lxc containers](https://archives.flockport.com/connect-lxc-containers-with-an-ipsec-vpn/), [strongswan documentation](https://docs.strongswan.org/docs/latest/howtos/introduction.html), [strongswan example](https://www.strongswan.org/testing/testresults/ikev2/nat-rw-psk/)

# Check AMF reachability
1. open a terminal and `sudo tcpdump -n host AMF-ip`
2. open another terminal and type `ping AMF-ip`.

You should see that traffic is exchanged in both directions.

# Configure gNB
Be sure to include in your configuration file:

* TAC, MCC, MNC and snssaiList as instructed
```
    tracking_area_code  =  1;
    plmn_list = ({ mcc = 001; mnc = 01; mnc_length = 2; snssaiList = ({ sst = 1; sd = 0x000017; }) }); # athonet
```

* AMF IP address correctly
```
    amf_ip_address      = ( { ipv4       = "AMF_ip_Athonet"; } );
```

* And lastly, the IP address of your container, being sure that the address falls both within the subnet granted for Network Elements and your lxc subnet
```
    NETWORK_INTERFACES :
    {
        GNB_IPV4_ADDRESS_FOR_NG_AMF              = "container_ip/24";
        GNB_IPV4_ADDRESS_FOR_NGU                 = "container_ip/24";
    };
```

An example of configuration file can be found here: [gnb.conf](https://github.com/ANTLab-polimi/antlab-ran/blob/main/ran/configurations/b210-remotecore/run_gnb_b210.sh)