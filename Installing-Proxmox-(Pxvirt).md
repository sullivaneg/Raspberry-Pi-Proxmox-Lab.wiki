# Overview
Proxmox natively isn't compatible with ARM infrastructure, so we're using a ported version by Jiangcuo: [pxvirt](https://github.com/jiangcuo/pxvirt). Since we're using Lite we can just install Proxmox right over the Raspberry Pi OS.

***
# Installing Proxmox
1. ```sudo curl -L https://mirrors.lierfang.com/pxcloud/lierfang.gpg -o /usr/share/keyrings/lierfang.gpg```
2. ```echo "deb [arch=arm64 signed-by=/usr/share/keyrings/lierfang.gpg] https://mirrors.lierfang.com/pxcloud/pxvirt bookworm main" | sudo tee /etc/apt/sources.list.d/pxvirt.list
deb [arch=arm64 signed-by=/usr/share/keyrings/lierfang.gpg] https://mirrors.lierfang.com/pxcloud/pxvirt bookworm main```
3. ```sudo apt update```
4. ```sudo apt install --allow-downgrades -y ifupdown2 pxvirt pve-manager=8.3.5-1+port2 qemu-server=8.3.8+port5 postfix open-iscsi```
> * **Errors: /etc/pve/local/pve-ssl.key: failed> /etc/pve/local/pve-ssl.key: failed>

> ## Troubleshooting key failure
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




