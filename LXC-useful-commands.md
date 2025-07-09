* `lxc list` shows the deployed containers
* `lxc start/restart/stop container-name`
* `lxc network list` shows the lxc-interface, with respective LAN and the binded interface
* `lxc network edit lxc-interface-name` to edit the network interface. Restart the containers to apport changes
* `lxc shell container-name` enters the shell of the active container-name. `exit` to go back to the host machine.
* `lxc file pull container-name/full-path-to-file .` launch this command from the host machine to pull a file from a container. Exec this command from the directory in which you want to copy the pulled file.
* `lxc config set container-name security.nesting true` && `lxc config set container-name security.privileged true` enables nested containers inside your LXC container AND turns your lxc container into a privileged one, meaning that the lxc root user is indeed the host root user. It reduces the isolation and, therefore, security; however, this must be done if you're deploying Docker within an LXC container.

