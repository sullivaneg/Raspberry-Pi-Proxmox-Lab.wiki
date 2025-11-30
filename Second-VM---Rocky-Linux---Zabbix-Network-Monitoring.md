# Overview 
The goal of this lab is to install an open source network monitoring tool called Zabbix on a Rocky Linux VM. I'm creating a new VM because Open Project requires a lot of resources so I want to be able to turn it off to access this if I need to. 

***
# Installation
**[Documentation](https://www.zabbix.com/download?zabbix=7.4&os_distribution=rocky_linux&os_version=10&components=server_frontend_agent&db=mysql&ws=apache)**<br>
1. Create New Rocky VM ([Entry](https://github.com/sullivaneg/Raspberry-Pi-Proxmox-Lab/wiki/First-VM---Rocky-Linux---Open-Project#setting-up-rocky-linux-vm)]
2. Install Rabbix repo
  * ```sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.4/release/rocky/10/noarch/zabbix-release-latest-7.4.el10.noarch.rpm```
  * ```sudo dnf clean all```
3. Install Zabbix server, frontend, agent
  * ```sudo dnf install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-sql-scripts zabbix-selinux-policy zabbix-agent```
4. SELinux Configuration
  * ```sudo setsebool -P httpd_can_connect_zabbix on```
  * ```sudo setsebool -P httpd_can_network_connect_db on```

## Database Creation
**[Documentation](https://www.zabbix.com/documentation/7.4/en/manual/appendix/install/db_scripts)**<br>

### Install MariaDB
1. ```sudo dnf update -y```
2. ```sudo dnf install -y mariadb-server```
3. ```sudo systemctl enable --now mariadb```
4. Checkpoint 1: Successfully Installed -> ```sudo systemctl status mariadb```<br>
<img width="923" height="176" alt="Screenshot 2025-11-29 at 10 53 21 PM" src="https://github.com/user-attachments/assets/04c7240b-317d-4204-a658-bbafce278f17" /><br>

### Secure the Installation
1. ```sudo mysql_secure_installation```
  * no current password
  * set root password
  * remove anonymous users
  * disallow root login remotely
  * remove test database
  * reload privilege table
2. ```sudo marinade -u root -p``` -> enter password

### Create Database and User
1. ```create database zabbix character set utf8mb4 collate utf8mb4_bin;```
2. ```create user 'zabbix'@'localhost' identified by '<password>';```
3. ```grant all privileges on zabbix.* to 'zabbix'@'localhost';```
4. ```SET GLOBAL log_bin_trust_function_creators = 1;```
5. ```quit```

### Import Database schema
1. ```zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -p zabbix```
2. Disable log_bin_trust_function_creators option after importing database schema 
  * mariadb -uroot -p
  * set global log_bin_trust_function_creators = 0;
  * quit

### Configure the database for Zabbix Server
1. ```sudo nano /etc/zabbix/zabbix_server.conf```
2. ```DBPassword=password``` -> Make sure this is the zabbix user password

## Start Zabbix Server and Agent Processes
1. ```systemctl restart zabbix-server zabbix-agent httpd php-fpm```
2. ```systemctl enable zabbix-server zabbix-agent httpd php-fpm```
3. ```sudo firewall-cmd --zone=public --permanent --add-service=http```
4. ```sudo firewall-cmd --zone=public --permanent --add-port=80/tcp```
5. ```sudo firewall-cmd --reload```







