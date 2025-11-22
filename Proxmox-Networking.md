# Objective
I can't currently add VM's to my Proxmox because there's no network bridge. We're going to configure the bridge.

***
# Housekeeping 
* Proxmox docs say to make sure that ifupdown is installed if running Proxmox on Debian. 
> * ```sudo apt install ifupdown2``` -> Output: Already installed
* Naming Conventions
> * en* -> Ethernet Device (for all Installations after 5.0, previously eth[N])
> * vmbr[N] -> Bridge
> * Bonds: bond[N], where 0 ≤ N (bond0, bond1, …)
< * VLANs: Simply add the VLAN number to the device name, separated by a period (eno1.50, bond1.30)
* Bridged Connection
> * In a Proxmox VE server in a private LAN, using an external gateway to reach the internet a Bridged model makes the most sense. This is also the default mode on new Proxmox VE installations.

***
# Configuring a Network Bridge
**Source: [How to create a vm bridge?](https://forum.proxmox.com/threads/how-to-create-a-vm-bridge.79766/)
1. Node name -> System -> Network -> Create -> Linux Bridge    
<img width="1033" height="437" alt="Screenshot 2025-11-22 at 3 23 49 PM" src="https://github.com/user-attachments/assets/1a768697-eb67-4785-a14e-25fe29883099" />    
2. Configure    
     
<img width="603" height="252" alt="Screenshot 2025-11-22 at 3 31 08 PM" src="https://github.com/user-attachments/assets/fdf7da9e-1c73-4867-be08-a9cdac9f775c" />
    


