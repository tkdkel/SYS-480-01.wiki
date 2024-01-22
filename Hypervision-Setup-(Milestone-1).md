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

## Firewall
