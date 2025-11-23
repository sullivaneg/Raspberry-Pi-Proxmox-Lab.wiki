# Objective
To set up a Rocky Linux VM on my Pxvirt server and install an open project server on it.

***
# Setting up Rocky Linux VM
1. Upload ISO to storage -> ISOs    
2. Right Click Node -> Create VM
3. Click through configurations
> **My Configurations**
> * 2 GB Memory
> * 25 GB Disk
> * 2 Core CPU
> * Rocky Linux 10.0 minimal ISO

4. In VM interface -> Start -> Console
5. GUI configuration. 
> * Add a root user
> * Add an admin user
> * Check IP/network configuration

**

# Installing Open Project with Docker Compose
* **Docs**: [Installation and Operation Guide](https://www.openproject.org/docs/installation-and-operations/)

1. Install git: ```sudo dnf install git```
2. Clone the open project-docker-compose repo: ```git clone https://github.com/opf/openproject-docker-compose.git --depth=1 --branch=stable/16 openproject```
3. ```cd openproject``` -> ```cp .env.example .env``` -> ```vi .env```    
> * Change open project_https=true    
    
<img width="828" height="319" alt="Screenshot 2025-11-22 at 8 03 21 PM" src="https://github.com/user-attachments/assets/8055f439-f724-4ad4-81b2-4250852fcbee" />    
    
4. We used the default OPDATA location that is used in the .env.example so we need to make sure that the folder exists, and that we have the right permissions:
> * ```sudo mkdir -p /var/openproject/assets``` - **Note**: -p means to make the parent directories as needed
> * ```sudo chown 1000:1000 -R /var/openproject/assets``` - **Note**: -R means that it changes the owner for the directory and everything inside it recursively. 1000 is also the first non-root user.

## Docker Compose Installation (Inside Openproject directory)
### Install RPM repo
1. ```sudo dnf -y install dnf-plugins-core``` -> Up to Date
2. ```sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo``` 
3. Install Docker Engine -> ```sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin```
4. Start Docker Engine -> ```sudo systemctl enable --now docker```
5. Verify Installation -> ```sudo docker run hello-world```    
    
<img width="739" height="298" alt="Screenshot 2025-11-22 at 8 19 03 PM" src="https://github.com/user-attachments/assets/35754d44-9c7d-49e5-9b7e-769b4cca8a6d" />    
***

5. ```OPENPROJECT_HTTPS=false docker compose up -d --build --pull always```    
    
<img width="671" height="224" alt="Screenshot 2025-11-22 at 8 23 06 PM" src="https://github.com/user-attachments/assets/a3a22e6f-4fe8-4296-a456-bc71e3899988" />
    
6. Navigate to http://localhost:8080

***
# Troubleshooting http://localhost:8080 not loading
## Firewall 
1. ```sudo firewall-cmd --zone=public --permanent --add-service=http```
2. ```sudo firewall-cmd --zone=public --permanent --add-port=8080/tcp```
3. ```sudo firewall-cmd --reload```

## Troubleshooting Command Outputs
* I can ping the Rocky Linux box IP from local machine 
* I CANNOT curl http://<ip>:8080
* ```sudo ss -tuln | grep 8080``` -> tcp LISTEN 127.0.0.1:8080 0.0.0.0:* (Only listening on local host)
> * Add ```ports:  - "<LAN IP>8080:80"``` to docker-compose.yml -> I bound it to my LAN IP so anyone on our local network can access it but no one else.
> * ```sudo docker compose down```
> * ```sudo docker compose up -d```
> * ```sudo ss -tuln | grep 8080```    
<img width="685" height="39" alt="image" src="https://github.com/user-attachments/assets/ae1d4417-ff5b-4ed4-b70a-22a524321ab7" />

## New problem! Web Page loads but wrong host-name config
<img width="421" height="107" alt="Screenshot 2025-11-22 at 8 49 17 PM" src="https://github.com/user-attachments/assets/8432bd4d-8069-4e43-98d1-4f99be0c1ed1" />    
    
1. ```sudo vi .env```
2. Change hostname config to <local IP>:8080
3. ```sudo docker compose down```
4. ```sudo docker compose up -d```
5. Success -> almost...

## New Problem: 502 Bad Gateway
* ```docker compose logs -n 100```
* My reverse proxy can't connect -> maybe changing my port binding to only my LAN affected the ability to communicate out to the proxy
* [Trusted Proxies Doc](https://caddyserver.com/docs/caddyfile/options#trusted-proxies)    

<img width="775" height="408" alt="Screenshot 2025-11-22 at 9 10 28 PM" src="https://github.com/user-attachments/assets/594a3fc0-e85e-4518-b741-481927534e06" />

* docker down then up

<img width="916" height="419" alt="Screenshot 2025-11-22 at 9 15 56 PM" src="https://github.com/user-attachments/assets/31bf47a1-e74d-4ea4-acd7-4f4ca2e712e6" />

* docker down then up
     
<img width="288" height="171" alt="Screenshot 2025-11-22 at 9 23 21 PM" src="https://github.com/user-attachments/assets/01b5adba-565a-455b-b507-78b503c2a8af" />     
    
* docker down then up
* After checking web logs -> its the proxy having a hard time -> I added 6000/tcp to my firewall
> * ```sudo firewall-cmd --zone=public --permanent --add-port=6000/tcp```

* docker down then up -> Not working
* sudo docker ps -> added ports 443/tcp 443/udp 2019/tcp and 80/tcp to firewall
* down-up
* Fixed: There was a mismatch where in my Caddyfile.Template web was listening at port 80 instead of 8080

***

# Success!
<img width="1512" height="635" alt="Screenshot 2025-11-22 at 10 20 26 PM" src="https://github.com/user-attachments/assets/ee5a0d05-3d86-4081-8c6f-b6df0fe9781d" />

***
TO DO
# Reconfigure Caddy Proxy for SSL
