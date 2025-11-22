# Overview
Proxmox natively isn't compatible with ARM infrastructure, so we're using a ported version by Jiangcuo: [pxvirt](https://github.com/jiangcuo/pxvirt). Since we're using Lite we can just install Proxmox right over the Raspberry Pi OS.

***
# Installing Proxmox
1. ```sudo curl -L https://mirrors.lierfang.com/pxcloud/lierfang.gpg -o /usr/share/keyrings/lierfang.gpg```
2. ```echo "deb [arch=arm64 signed-by=/usr/share/keyrings/lierfang.gpg] https://mirrors.lierfang.com/pxcloud/pxvirt bookworm main" | sudo tee /etc/apt/sources.list.d/pxvirt.list deb [arch=arm64 signed by=/usr/share/keyrings/lierfang.gpg] https://mirrors.lierfang.com/pxcloud/pxvirt bookworm main```
3. ```sudo apt update```
4. ```sudo apt install --allow-downgrades -y ifupdown2 pxvirt pve-manager=8.3.5-1+port2 qemu-server=8.3.8+port5 postfix open-iscsi```
> * **Errors: /etc/pve/local/pve-ssl.key: failed> /etc/pve/local/pve-ssl.key: failed>

> ### Troubleshooting key failure
> 1. ```pvecm updatecerts -f```    
>      
> <img width="418" height="75" alt="Screenshot 2025-11-22 at 1 58 21 PM" src="https://github.com/user-attachments/assets/894256a0-8a42-433d-a122-dfcbdd6fdcd7" />    
>     
> 2. Check connectivity ```ping 1.1.1.1``` -> Successful
> 3. ```systemctl restart pve-cluster```    
>      
> <img width="677" height="128" alt="Screenshot 2025-11-22 at 2 00 15 PM" src="https://github.com/user-attachments/assets/3a665050-401c-47c6-989e-786b779ff271" />    
>     
> 4. ```systemctl status pve-cluster.service```    
>     
> <img width="580" height="173" alt="Screenshot 2025-11-22 at 2 01 18 PM" src="https://github.com/user-attachments/assets/5d3b4d5e-a266-4cbc-a53f-37ded55277e5" />     
>     
> 5. ```journalctl -xeu pve-cluster.service```
> * Failed to start pve-cluster.service
> 6. ```cat /etc/hosts```
> 7. Tried manually adding IP and hostname to /etc/hosts
> 8. ```systemctl restart pve-cluster```
> 9. ```systemctl status pve-cluster.service```
>     
> <img width="589" height="213" alt="Screenshot 2025-11-22 at 2 04 52 PM" src="https://github.com/user-attachments/assets/ba16bd99-4383-47b3-bcb1-a703b81581e6" />    

5. Tried to access from browser ```https//<192.168.x.x:8006``` -> Not loading

### Troubleshooting web interface not loading
1. ```ss -tulpn | grep 8006```     
    
<img width="543" height="32" alt="Screenshot 2025-11-22 at 2 09 17 PM" src="https://github.com/user-attachments/assets/ecb0666a-09b4-414a-9973-ca786b5b2fd5" />     
     
2. ```sudo iptables -L -n | grep 8006``` -> Output: None
3. ```sudo iptables -A INPUT -p tcp --dport 8006 -j ACCEPT```
4. ```sudo iptables -L -n | grep 8006``` 
<img width="544" height="33" alt="Screenshot 2025-11-22 at 2 10 54 PM" src="https://github.com/user-attachments/assets/3629c518-9f8c-4940-bdec-e1033f61a520" />     
    
5. ```systemctl status pveproxy```     
     
<img width="636" height="296" alt="Screenshot 2025-11-22 at 2 11 39 PM" src="https://github.com/user-attachments/assets/c8c1811d-7453-4ccc-a62f-dacce282abaa" />     
    
<img width="603" height="74" alt="Screenshot 2025-11-22 at 2 12 01 PM" src="https://github.com/user-attachments/assets/24bd8a26-a3ea-48da-8328-1bdb9c2987a7" />

6. ```mv /etc/pve/local/pve-ssl.key /etc/pve/local/pve-ssl.key-bak``` -> Output: ```mv: cannot stat '/etc/pve/local/pve-ssl.key': No such file or directory```
7. ```pvecm updatecerts -f```    
    
<img width="386" height="72" alt="Screenshot 2025-11-22 at 2 13 09 PM" src="https://github.com/user-attachments/assets/831e6227-afaf-49bd-baa6-54d5c6f54ca2" />    
    
8. Stop all the Prox services: ```systemctl stop pve-cluster``` -> ```systemctl stop corosync``` -> ```systemctl stop pvedaemon``` -> ```systemctl stop pveproxy``` -> ```systemctl stop pvestatd``` 
9. I only started these two Prox services, which I think was a mistake on my part: ```systemctl start pve-cluster``` -> ```systemctl start corosync```
10. ```pvecm updatecerts -f``` -> Failed
11. ```ls -ld /etc/pve``` -> Output: drwxr-xr-x 2 root www-data 0 Dec 31  1969 /etc/pve
12. ```ls -ld /var/lib/pve-cluster``` -> drwxr-xr-x 2 root root 4096 Nov 20 00:56 /var/lib/pve-cluster
13. ```sudo systemctl stop pve-cluster```
14. ```mount | grep pve``` -> Output: None
15. ```sudo chown root:root /etc/pve```
16. ```sudo chmod 755 /etc/pve```
17. ```sudo chown root:www-data /var/lib/pve-cluster```
18. ```sudo chmod 700 /var/lib/pve-cluster```
19. ```sudo systemctl start pve-cluster```
20. ```sudo systemctl restart pvedaemon```
21. ```sudo systemctl restart pveproxy```
22. ```mount | grep pve``` -> Output: /dev/fuse on /etc/pve type fuse (rw,nosuid,nodev,relatime,user_id=0,group_id=0,default_permissions,allow_other)
23. ```sudo systemctl stop pve-cluster```
24. ```sudo mv /var/lib/pve-cluster/config.db /var/lib/pve-cluster/config.db.bak```
25. ```sudo systemctl start pve-cluster```
26. ```sudo pvecm updatecerts -f```    
    
<img width="543" height="170" alt="Screenshot 2025-11-22 at 2 21 58 PM" src="https://github.com/user-attachments/assets/ad81c90f-4cd8-4c20-9cdc-73fcd733dd21" />    
    
27. ```sudo systemctl restart pveproxy```

# Accessing the Web Interface
   
<img width="1511" height="444" alt="Screenshot 2025-11-22 at 2 24 16 PM" src="https://github.com/user-attachments/assets/42395e74-300d-4496-917c-ce2677b88920" />    
   







    



