# Difference
Raspberry Pi connect is a good option if you don't have a monitor and you're running Raspberry Pi OS (w/ a Desktop) since it allows you to screen share. Setting up RPI Connect requires a connection of some sort (ssh, monitor, etc.). Since I'm using a command line RPI OS, connecting shows me the same output as SSHing in. However I set both up to test.

***
# SSHing into my Pi
## Finding IP address using nmap
I didn't have a micro hdmi cord for my Pi so I was doing an entirely headless set up. So I had to use other means to get the IP address of my Pi. I used Nmap. 
* I have the nmap GUI on my laptop 
* ```nmap -sn 192.168.1.0/24```

## SSHing in 
* ```ssh weevil@<192.168.x.x>```
* Type in password    

<img width="579" height="243" alt="Screenshot 2025-11-22 at 1 40 48 PM" src="https://github.com/user-attachments/assets/b30ab240-f64b-4272-9cd8-1ae06fdf17af" />

# Raspberry Pi Connect (For Pi OS Lite)
1. Go to [https://connect.raspberrypi.com](https://connect.raspberrypi.com) on the machine you want to access your pi from and create an account.
2. SSH into your pi or use a monitor and keyboard
3. ```sudo apt install rpi-connect-lite```
4. ```rip-connect on``` <img width="302" height="32" alt="Screenshot 2025-11-22 at 1 47 23 PM" src="https://github.com/user-attachments/assets/55afad09-d940-4f0c-9886-d22e1f527caf" />
5. ```rip-connect signin``` -> This should give you a link to navigate to on your desired machine
6. Finish the signin process
7. You should be able to access your Pi from RPI Connect now.   
    
<img width="804" height="343" alt="Screenshot 2025-11-22 at 1 48 40 PM" src="https://github.com/user-attachments/assets/67125d36-2b85-47f5-bcf9-3078d964cc14" />     

<img width="714" height="278" alt="Screenshot 2025-11-22 at 1 50 19 PM" src="https://github.com/user-attachments/assets/ddf071df-5f5e-4483-8687-d79f967394aa" />

