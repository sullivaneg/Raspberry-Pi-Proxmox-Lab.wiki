# Objective
First part of Proxmox Project. Initial Hardware setup and OS Configuration.

***
# Hardware
## General Cabling
1. Plug in Ethernet Cable
2. (Install OS on Micro SD -> Information below)
3. Plug Micro SD into MicroSD slot
4. Plug in Power Cord

## SSDs
1. I plugged both SATA Cables into each SSD and then connected the 2-Ch SATA Power Supplies and the 2-ch SATA data connectors to the extension board.
2. Connect the extension board to RPi HAT interface.
3. Connect the PCIe to the extension board and the Raspberry Pi's PCIe interface. Make sure the arrows line up:    

<img width="691" height="339" alt="Screenshot 2025-11-22 at 12 28 39 PM" src="https://github.com/user-attachments/assets/69b8c2a5-55ee-4447-a5e6-2c7632a1aa42" />

*** 
# Installing and Configuring OS
1. Install Raspberry Pi Imager
2. Plug in the SD Card to USB C adapter. 
3. Open Raspberry Pi Imager
<img width="680" height="422" alt="Screenshot 2025-11-22 at 12 37 07 PM" src="https://github.com/user-attachments/assets/2157e27b-c859-435b-b3ba-18fad617b18f" />
4. Select Raspberry Pi Device: Raspberry Pi 5
5. Choose and Operating System: Raspberry Pi OS (other) -> Raspberry Pi OS (Legacy, 64-bit) Lite
6. Choose Storage: Choose the SD Card just inserted

<img width="681" height="289" alt="Screenshot 2025-11-22 at 12 44 22 PM" src="https://github.com/user-attachments/assets/feddf6bd-31b3-419c-bb97-fd450cc2899e" />

7. Apply OS Customization settings -> Edit Settings (**Important**: If you plan to SSH into your machine you will need to edit these settings)
8. Edit "General" Tab
> * Set Hostname
> * Set a Username and password for the root account (Remember this -> You will need it to SSH in)
> * Configure wireless LAN
> * Set Locale Settings (helpful for doing tasks that require time to be correct)
9. Edit "Services" Tab (**SSH**)
> * Enable SSH
> * I choose to use password authentication but you can also choose public-key authentication only.
10. Edit "Options" Tab -- Optional
> * I set my media to eject when finished
> * You can enable and disable telemetry. With it enabled Imager will phone home so Raspberry Pi can record the number of uses of each OS
11. Save -> Would you like to apply OS Customization settings? **Yes**
12. Yes to the warning (make sure there's nothing important on the SD card)
13. Make sure the SD card ejected properly 
14. Remove SD card and plug into Pi
