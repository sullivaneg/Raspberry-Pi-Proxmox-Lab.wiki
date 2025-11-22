# Objective
To partition my two SSDs and create a ZFS pool with both of them. 

***

# ZFS Setup
1. ```sudo apt update```
2. ```sudo apt install parted```
3. ```lsblk``` lists all the block devices
 * My two SSDs are listed as ```sda``` and ```sdb```
4. ```sudo apt install zfs-dkms zfsutils-linux -y```
5. Check: ```lsmod | grep zfs```   

<img width="337" height="44" alt="Screenshot 2025-11-22 at 1 27 59 PM" src="https://github.com/user-attachments/assets/0f251747-2fcd-4ca3-81d5-36fe51bd95a4" />     
    
6. Create the mirrored zfs pool named "rpool" with sda and sdb: ```sudo pool create -f -o ashift=12 rpool mirror /dev/sda /dev/sdb```
7. ```pool status rpool```    

<img width="406" height="171" alt="Screenshot 2025-11-22 at 1 29 20 PM" src="https://github.com/user-attachments/assets/a246eeaf-dc5b-4d4d-9aff-cf8cf5e106d9" />
