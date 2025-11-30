# Objective
Welcome to the Raspberry-Pi-Proxmox-Lab wiki!

The goal of this project is to use a Raspberry Pi to host some lightweight VMs or LXC's using a ported version of Proxmox for ARM. I'm doing this as an intro into proxmox and building a virtual network for my more high powered servers that I'm going to run a Proxmox homelab on.

***

## Hardware I used
* [Raspberry Pi 5 w/ 16 GB RAM](https://www.raspberrypi.com/products/raspberry-pi-5/)
* [PCIe to 2-Ch SATA Adapter for Raspberry Pi 5](https://www.waveshare.com/pcie-to-2-ch-sata-hat-plus.htm)
* x2 [500GB SATA 2.5 inch SSD 870 EVO](https://www.samsung.com/us/televisions-home-theater/tvs/all-tvs/)
* [27w USB-C Power Supply](https://www.canakit.com/official-raspberry-pi-5-power-supply-27w-usb-c.html)
* [SanDisk Ultra microSD with SD Adapter - 128GB](https://shop.sandisk.com/products/memory-cards/microsd-cards/sandisk-ultra-uhs-i-microsd?sku=SDSQUAB-128G-GN6MA)
* USB-C SD card reader for Mac
* Oscillating Desktop Fan (For cooling until I get a better cooling solution)
* Ethernet Cord

## Software/OS I used
* NMap
* Raspberry Pi Imager
* Raspberry Pi OS (Legacy, 64-bit) Lite (Important! The Proxmox port I'm using, I believe only works on Bookworm and not Trixie.)
* [Pxvirt (Proxmox port for ARM)](https://github.com/jiangcuo/pxvirt)

## Online Resources I used
* [Installing Proxmox 8.1 on Raspberry Pi 5](https://www.youtube.com/watch?v=oe1_JVl63a0)
* [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)

***
# Table of Contents
* [[Hardware and OS Installation]]
* [[SSH connection and Raspberry PI Connect]]
* [[ZFS Setup for SSDs]]
* [[Installing Proxmox (Pxvirt)]]
* [[Proxmox Networking]]
* [[Proxmox SSH Authentication]]
* [[How to set up a LXC]]
* [[First VM - Rocky Linux - Open Project]]
* [[Second VM - Rocky Linux - Zabbix Network Monitoring]]