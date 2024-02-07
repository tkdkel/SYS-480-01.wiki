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

# VMWare Tools
After the machine was updated, I installed VMWare Tools on the machine by right-clicking dc1 on the console, going to Guest OS, then clicking "Install VMWare Tools". I had to restart the VM before launching a console. I set VMWare Tools up by going to the D:\ drive and running `setup64`.

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/2150163b-963e-4163-b5a8-3caaf25e83dd)

I used the typical install:

![image](https://github.com/tkdkel/SYS-480-01/assets/71239751/1af6af2e-6932-482f-9d38-73f25908965b)
