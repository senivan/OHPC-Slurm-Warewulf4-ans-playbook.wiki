There are 2 main ways this cluster config can be replicated by one of 2 ways

## 1. Ansible playbook
A more complete way to replicate this setup, however it's less stable. If you are ready to fix some issues, especially with newer versions of the software you can go this route.
## 2. Official Bash script
Very well documented script that provides a barebone setup that's still working, but needs changes.

## Known issues and their fixes
- Internal interface drops it's ip address, if dhcpd is not running in ~5 seconds after setting. To combat this startup script should be used, it's structure seen in ansible:
```bash
#!/bin/bash
echo "Startup script ran at $(date)" >> /var/log/mystartup.log
ip addr add "internal ip in CIDR notation" broadcast + dev "internal_interface"|| true
systemctl restart dhcpd
```
Than using systemd we make it run on startup.
