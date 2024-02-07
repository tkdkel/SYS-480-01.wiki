# Installing Windows 2019 Server
### Creating the VM
I started the milestone by creating a Windows 2019 Server VM. I got the ISO file from the X:\ drive and put it into my datastore under the ISOs folder. Following that, I went to Create/Register VM under the Virtual Machines tab and followed a process similar to the process I used to set up the other VMs. I named the machine dc1 and set the guest OS family/version to Windows/Microsoft Windows Server 2019.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/8892142f-c906-4757-ab8b-536bd7ead69d)

I used the following settings for the VM:
* CPUs: 2
* Memory: 4 GB
* Storage: 90 GB
* Network Adapter: VM Network
Then I used the ISO file that I put in the datastore as the CD/DVD Drive.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/41aead0b-7651-44f5-bc02-08a005880ac6)

>This went extremely slow for some reason. The entire server was lagging pretty badly while I was working on this milestone

### Booting Windows
Starting the boot, I chose EFI VMWare Virtual SATA CDROM Drive (0.0), since that's where the ISO was
>I almost made the mistake of clicking "Boot normally". Don't do that

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/3aa6e05f-fe55-4ba9-b78d-14c100d15624)

>NOTE: This didn't work at first. I would hit enter and nothing would happen. I refreshed the machine and then it was fine, so I'll take it.

During the setup, I used the following options:
* OS: Windows Server 2019 Standard Evaluation (Desktop Experience)
* Installation type: Custom


![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/feec9212-a542-4be5-8e6e-9885b90dc3ce)
![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/adb4b990-8506-40ac-bf2a-1f3e80e9b5f2)

That started the installation, which also took a while (~1 hour). Once the VM started up, I was prompted for an admin password. I didn't set a password and hit CTRL+SHIFT+F3, which allowed me to enter audit mode. With that, I was able to use Powershell and set up everything else with the `sconfig` command.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/643b476e-fd2f-4ae0-891a-264903072afb)

Under Date and Time, I set the timezone to US Eastern. Then I went to Windows Update Settings and changed it to Manual. Once that was set, I downloaded all updates.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/0471dc64-e71e-489c-b617-fc080e9faff8)

>NOTE: This also took an insane amount of time. The school's WiFi was *really* struggling

# VMWare Tools and Networking
### VMWare Tools
After the machine was updated, I installed VMWare Tools on the machine by right-clicking dc1 on the console, going to Guest OS, then clicking "Install VMWare Tools". I had to restart the VM before launching a console. I set VMWare Tools up by going to the D:\ drive and running `setup64`.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/2150163b-963e-4163-b5a8-3caaf25e83dd)

I used the typical install:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/1af6af2e-6932-482f-9d38-73f25908965b)

Once it prompted me to restart, I did. This installed VM Tools fully. 

### Script
After restarting, I used the `wget` command to retrieve the script that was given in the lab. I edited the script with the following:
* Commented last 2 lines
* Uncommented all lines that had to do with deploying the user

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/390c55b7-1b6a-471f-b6ac-2b375f655d24)

>NOTE: Final version of script

I had to unblock the file and change the execution policy on it, which I did through Powershell:
```
Unblock-File .\sysprep.ps1
Set-ExecutionPolicy RemoteSigned
```
I ran the script, which created a deployer user and allowed me to set a password.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/7e745e0c-ffae-4978-873a-c119696f269b)
 
Following this, I restarted the machine. Once it restarted, I went back into the ps1 and copied the last line `C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml` and ran it in Powershell.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/a90f3f3a-9187-4a16-8106-87b9315a1708)

The VM automatically shut itself off and I took a snapshot of it, which I named "base".

### Networking
The first thing I did was change the network adapter over to the 480-WAN. This is extremely important since we had a few people broadcasting to everyone else. On startup, I was prompted to enter an Administrator password.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/4abdcf2c-17e5-497a-aede-44be871fa3e8)

Once I was logged in, I opened up the network settings and changed them to the following:
* IP: `10.0.17.4`
* Subnet: `255.255.255.0`
* Gateway: `10.0.17.2`
* DNS: `10.0.17.2`

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/7e471223-573d-445d-8def-d7378895502b)

I set the also set the hostname using `Rename-Computer NewName "dc1"`. 

### SSH From Xubuntu
From this point onward, I did everything from xubuntu-wan instead of usnig dc1. I did this by SSH'ing with the command `ssh deployer@10.0.17.4`.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/bc3a204a-79a7-4115-b677-d6c57c2aa438)

I started by installing AD:
```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "kel.local"
```
Then I added an AD user:
```
New-ADUser -Name kel-adm -AccountPassword $password(Read-Host -AsSecureString "Password") -Passwordneverexpires $true -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members kel-adm
Add-ADGroupMember -Identity "Enterprise Admins" -Members kel-adm
```

I added DNS as well:
```
Install-WindowsFeature DNS -IncludeManagement
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ZoneFile "17.0.10.in-addr.arpa.dns"
Add-DnsServerResourceRecordA -CreatePtr -Name "3" -ZoneName "kel.local" -AllowUpdateAny -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -CreatePtr -Name "2" -ZoneName "kel.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -CreatePtr -Name "100" -ZoneName "kel.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.kel.local."
```
Then I added DHCP:
```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
```
And gave DHCP a scope:
```
Add-DHCPServer4Scope -Name "scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4Scope -ScopeID 10.0.17.0 -Name "scope" -State Active -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain dc1.kel.local -DnsServer 10.0.17.4 -Router 10.0.17.2
```

# Brief Reflection
I suffered through this assignment. Whenever I tried to work on it, it went incredibly slow and lagged out multiple times. I spent an entire day just trying to get the VM set up with the updates. I also thought I did DHCP and DNS wrong and it turns out that my firewall just bricked itself and needed a restart because of how long I was working on this for. Then I forgot to reset my DNS on xubuntu-wan. This one was rough.