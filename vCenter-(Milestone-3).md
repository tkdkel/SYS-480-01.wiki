# Downloading vCenter
### Mounting the ISO
To start, I had to change the xubuntu-wan ISO file. I went into settings and set the CD/DVD drive to Datastore ISO file. Then I Set the Media to VMware VCSA.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/a51717b4-7804-4ca1-aac4-f4f44a9c87a8)

>Note: There's no need to restart the machine. Just make sure the "connected" check box is actually clicked

### Installing
To start installing, I went to the drive with `cd /media/kel/VMware\ VSCA/vcsa-ui-installer\lin64` and ran the installer. This made a GUI pop up.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/0393d4a1-23a4-4c56-8189-6142a9a277b0)

I went through the first two pages, which didn't require any setup. Once I got to the tab that said "VCenter server deployment", I set the IP to my EXSi address. 

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/83673f73-9cb4-47f7-a2d9-a596d9eedc4b)

Then I set the VM name to vcenter:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/a194809c-2df6-4c20-abf9-91efac4b1070)

I also made sure to enable thin provisioning. I set up the network with the following:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/f311b1b2-29e4-4c80-999d-c3ff6c891815)

Then I sat and waited (again) for the server to launch. 

# Server Setup
### Deployment
After the first stage of deploying the server, I started using the setup wizard. I synchronized the timezone with my EXSi host and allowed SSH. This is what the setup wound up looking like:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/d8480f15-300c-4eda-a3fa-3eed601a047d)

After it was installed, it gave me a web address (https://vcenter.kel.local:443) to use. I went to this and logged in with administrator@vsphere.local. Once I logged in, I created a datacenter and added EXSi as a host.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/5c71b67f-9fb9-4638-9612-314d42ba0df3)

Then I could see my VMs. 

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/5c6f3d71-028d-409b-a09f-a355e6eccadb)
 