# Initial Setup
## Installing EXSi
In order to install EXSi, the following steps were taken:
1. Navigated to my assigned IP `192.168.7.60`
2. Plugged a USB into the physical server containing the EXSi installation 
> NOTE: My server number was 20
3. Accessed iKVM via the Remote Control tab in the IPMI system
4. Installed EXSi and configured networking via the "System Customization" screen
> NOTE: I forgot to take screenshots for this part, which is why I only have a list of steps. The rest of the documentation should be more detailed

## ISOs and Networking
Following the setup, I had one datastore available. Some people could add a second datastore based on their installation, but I didn't. This means I just used the default datastore to hold my ISOs.

First, I renamed my datastore to `datastore-super20`. After this, I went into the datastore and created a new directory called `ISOs`. Once the directory was created, I was able to upload the ISOs to the directory from the shared cyber folder.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/56c70785-06a1-4777-aea7-a3ac17b2d152)

Once the ISOs were uploaded, I created a new virtual switch. This switch was to act as the WAN.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/640b03ce-ce58-4de4-b18c-5cca0d0bbfd7)

The WAN also needed a port group. I created a port group that was also called `480-WAN` that would be connected to the switch. 

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/5f80701b-e601-413b-b2ea-a1c7e660b137)

# Firewall
## Creating the Firewall
With the ISOs uploaded, I was able to create a new virtual machine using the pfSense ISO:
1. Created a new VM under the VMs tab
2. Set the name to 480-fw
3. Set compatibility to EXSi 7.0 VM
4. Set the OS family and version to Linux and Debian GNU/Linux 10 (64-bit)

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/f94a30f1-0d9c-4bdd-8dcc-4de74afe4aa3)

5. Selected `datastore-super20` as the storage
6. Gave it 1024 MB of memory
7. Gave Hard Disk 1 8 GB
8. Set Network Adapter 1 to the VM Network and Network Adapter 2 to 480-WAN
9. Imported the pfSense ISO as the image to create the VM off of

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/2dc2de84-e547-4b9e-aedd-88c8a7543e31)

10. Launched the firewall

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/7061294b-a694-4a91-9171-f4e9b30209c5)

## Firewall Networking
The pfSense firewall needed both the LAN and the WAN setup. This was achieved by doing the following:
1. Set WAN to vmx0 and LAN to vmx1
2. Assigned the IP `192.168.7.60/24` to WAN
3. Set the upstream gateway to `192.168.7.250`
4. Assigned `10.0.17.2` to LAN

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/c4bd148e-9634-4a5b-b823-56e9fbc49b79)

Once the networks were set up I tested by pinging `8.8.8.8`, which worked. 

# Xubuntu-WAN
## Creating the VM
Similar to the firewall, a new VM had to be created to host Ubuntu on it. 
1. Named the vm `xubuntu-wan`
2. Set compatibility to EXSi 7.0 vm
3. Set guest OS family/version to Linux/Ubuntu

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/3f8ad24a-0812-4992-9053-a572ca3715bb)

4. Gave the machine 2 CPUs with 3 GB of RAM
5. Set the hard disk to be 30 GB

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/71e2c3f0-27d5-4615-a71e-e1ed331071ce)

6. Put the disk provisioning to thin provisioning
7. Set network adapter 1 to VM Network
8. Set up the VM to launch with the xubuntu ISO

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/61bf22ce-610b-4a0e-a412-e0553073d1ca)

## Xubuntu Setup
Once the VM was created, it needed to be launched and configured. I started with the minimal installation option when prompted:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/71bfaf27-a18e-4998-95fa-c3aecad50c72)

This installation took a lot longer than I thought it would, but once it was done I had to set up the connection to the firewall. I did this by doing the following steps:
1. Opened up the wired connection in the network settings of the xubuntu machine
2. Set the IP address to `10.0.17.100/24`
3. Set the gateway to `10.0.17.2`
4. Set `192.168.4.4` and `192.168.4.5` as the DNS servers (cyber.local DNS)

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/d8ab8bdb-eeb2-492d-bfd8-3bbc70421c18)

Following this, I restarted both of my machines and I was able to access the internet on xubuntu. 
