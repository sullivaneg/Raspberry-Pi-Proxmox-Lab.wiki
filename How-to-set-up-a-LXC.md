# Objective 
Set up an Open Project server on a Rocky Linux LXC in Proxmox.

***
# Setup
1. Create a pool    
    
<img width="1082" height="544" alt="Screenshot 2025-11-22 at 3 01 13 PM" src="https://github.com/user-attachments/assets/0abcc33f-c714-4166-b2f4-e30f2fd0d662" />   

2. Go to Datacenter -> Storage -> Add -> ZFS to add my drives to the storage 
    
3. Go to your storage in the left hand menu -> Right click -> CT Templates -> Templates or download from URL 
    
<img width="893" height="515" alt="Screenshot 2025-11-22 at 3 02 23 PM" src="https://github.com/user-attachments/assets/093ec7c2-27dc-45b6-8148-484fd882660b" />    
    
4. I chose the Rocky Linux LXC.   
    
<img width="801" height="380" alt="Screenshot 2025-11-22 at 3 03 19 PM" src="https://github.com/user-attachments/assets/8f2b48a2-ef46-49d5-b7df-250ea4c9c6c0" />    
    
5. Right click on your node -> Create CT.   

<img width="339" height="289" alt="image" src="https://github.com/user-attachments/assets/7faae200-f159-4a30-8e96-5d282f82137e" />    

6. Configure "General"    

> <img width="721" height="357" alt="Screenshot 2025-11-22 at 3 14 26 PM" src="https://github.com/user-attachments/assets/d624bd8d-835a-4421-b7e1-969d27868308" />

7. Configure "Template"

<img width="639" height="207" alt="Screenshot 2025-11-22 at 3 15 05 PM" src="https://github.com/user-attachments/assets/2a153734-5d68-4c89-aa74-87334d6239c7" />
    
8. Configure "Disks"
    
<img width="647" height="243" alt="Screenshot 2025-11-22 at 3 17 26 PM" src="https://github.com/user-attachments/assets/65606d41-68f8-44c1-ac8c-e9ab98430a0c" />     
    
9. Configure "CPU" : OpenProject recommends 4 core - 4 Gig RAM for 200 users, since only two people are going to be on my local network, I'm doing 2 core - 2 Gig RAM with some scripting down the line to monitor CPU usage.
    
<img width="559" height="208" alt="Screenshot 2025-11-22 at 3 19 24 PM" src="https://github.com/user-attachments/assets/2538dabe-25b3-4d51-b90b-7b0703eeada7" />     
    
10. Configure "Memory"
    
<img width="582" height="198" alt="Screenshot 2025-11-22 at 3 34 22 PM" src="https://github.com/user-attachments/assets/61e28014-8f53-4bb9-9453-189f6cc90686" />    
    
11. Configure "Network"
    
<img width="724" height="322" alt="image" src="https://github.com/user-attachments/assets/b6527705-2877-47a5-800f-c91b6e052a20" />    
    
12. Keep Defaults for DNS for now
13. Confirm

