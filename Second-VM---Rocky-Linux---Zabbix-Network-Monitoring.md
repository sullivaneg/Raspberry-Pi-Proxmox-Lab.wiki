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

<img width="841" height="722" alt="Screenshot 2025-11-30 at 12 26 28 AM" src="https://github.com/user-attachments/assets/27dfd11b-8891-4826-bb40-790d668b8f1c" /><br>

6. ```sudo firewall-cmd --zone=public --permanent --add-service=zabbix-server```
7. ```sudo firewall-cmd --reload```
8. ```sudo systemctl enable Zabbix-server httpd php-fpm --now```
9. Access Zabbix by <ip>/zabbix in a web browser<br>
<img width="717" height="409" alt="Screenshot 2025-11-30 at 12 41 53 AM" src="https://github.com/user-attachments/assets/c82d87ba-a528-4c54-9e97-5f1f1041a857" />

***

# Zabbix Configuration
1. Check Prerequisites<br>
<img width="822" height="311" alt="Screenshot 2025-11-30 at 12 43 35 AM" src="https://github.com/user-attachments/assets/56df8ae7-73f8-4363-8ad6-350b961bc683" /><br>
2. Configure DB Connection
3. Settings<br>
<img width="609" height="351" alt="Screenshot 2025-11-30 at 12 46 28 AM" src="https://github.com/user-attachments/assets/ca8ce28f-223c-4955-9042-1ae6841e5da7" /><br>

### Encrypting Connections from Web Interface
#### Create a self-signed certificate
1. ```sudo mkdir -p /etc/zabbix/ssl && cd /etc/zabbix/ssl```
2. ```sudo dnf install openssl -y```
2. Generate CA Private Key -> ```sudo openssl genrsa -out ca.key 2048```
3. Generate Certificate -> ```sudo openssl req -new -x509 -days 3650 -key ca.key -out ca.crt``` -> I used defaults
4. Generate private key -> ```sudo openssl genrsa -out server.key 2048.​```
5. Cert signing request -> ```sudo openssl req -new -key server.key -out server.csr``` (set CN=zabbix-server)
6. Sign the certificate -> ```sudo openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt```
7. Generate frontend private key -> ```sudo openssl genrsa -out frontend.key 2048.```
8. Generate frontend Cert-signing request: ```sudo openssl req -new -key frontend.key -out frontend.csr``` (set CN=zabbix-frontend)
9. Sign front end cert -> ```sudo openssl x509 -req -days 365 -in frontend.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out frontend.crt```
10. Set permissions -> ```sudo chown zabbix:zabbix *.key *.crt && sudo chmod 600 *.key && sudo chmod 644 *.crt```

#### Change Config file
1. ```sudo nano /etc/zabbix/zabbix_server.conf```
2. Change config file<br>
```    
TLSFrontendAccept=cert
TLSCAFile=/etc/zabbix/ssl/ca.crt
TLSCertFile=/etc/zabbix/ssl/server.crt
TLSKeyFile=/etc/zabbix/ssl/server.key    
```
3. ```sudo systemctl restart zabbix-server```

### Configure TLS from the Web Interface
<img width="596" height="403" alt="Screenshot 2025-11-30 at 1 12 10 AM" src="https://github.com/user-attachments/assets/b56df1e6-3120-44de-b5c4-68927aa45f25" />

#### Troubleshooting
1. ```cd /etc/zabbix/ssl``` -> ```sudo chown zabbix:zabbix server.key frontend.key ca.key```
2. ```sudo chmod 600 server.key frontend.key ca.key```
3. ```sudo chmod 644 server.crt frontend.crt ca.crt``` -> Nope
4. Issue: I forgot this line in the config file: TLSFrontendAccept=cert
5. Restart zabbix-server -> Still not working
6. Changing Directory permissions:<br>
<img width="684" height="504" alt="Screenshot 2025-11-30 at 1 48 00 AM" src="https://github.com/user-attachments/assets/10bc4202-5685-4ed3-a69e-cd586160eda6" /><br>
7. I'm just going to copy everything to the apache root directory
* I moved everything to my apache root directory and only changed the file path of the key file on the web interface and now it works! Writing this note in case it breaks later.<br>

<img width="618" height="195" alt="Screenshot 2025-11-30 at 2 04 35 AM" src="https://github.com/user-attachments/assets/3921e529-05c0-47b5-97c4-b86ea6486ec2" />

### Success
<img width="990" height="478" alt="Screenshot 2025-11-30 at 2 11 45 AM" src="https://github.com/user-attachments/assets/cc3e8873-0902-4fc6-b385-5a46e76d0fc9" />


