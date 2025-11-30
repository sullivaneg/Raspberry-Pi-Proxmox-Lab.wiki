# Overview 
The goal of this lab is to install an open source network monitoring tool called Zabbix on a Rocky Linux VM. I'm creating a new VM because Open Project requires a lot of resources so I want to be able to turn it off to access this if I need to. 

***
# Installation
**[Documentation](https://www.zabbix.com/download?zabbix=7.4&os_distribution=rocky_linux&os_version=10&components=server_frontend_agent&db=mysql&ws=apache)**<br>
1. Create New Rocky VM ([Entry](https://github.com/sullivaneg/Raspberry-Pi-Proxmox-Lab/wiki/First-VM---Rocky-Linux---Open-Project#setting-up-rocky-linux-vm)]
2. Check and disable Zabbix packages provided by EPEL if it's installed. Edit /etc/yum.repos.d/epel.repo<br>
```     
[epel]
...
excludepkgs=zabbix*
```    
3. Install Rabbix repo
  * ```sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.4/release/rocky/10/noarch/zabbix-release-latest-7.4.el10.noarch.rpm```
  * ```sudo dnf clean all```
4. Install Zabbix

