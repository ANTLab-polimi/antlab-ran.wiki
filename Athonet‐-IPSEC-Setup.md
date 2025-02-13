# Instructions for Ubuntu 22.04
1. Install Strongswan client `sudo apt update && sudo apt install strongswan`
2. Copy ipsec.conf and ipsec.secrets in `/etc/`
3. Enable strongswan's service `sudo systemctl enable strongswan-started`
3. Restart ipsec `sudo ipsec restart`
4. Verify `sudo ipsec status`
5. If `sudo ipsec status` doesn't show anything, 

