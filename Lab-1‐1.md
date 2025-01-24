
[Kcmalinda Hlordsz](mailto:kcmalinda.hlordsz@mymail.champlain.edu) [Riley Bashaw](mailto:riley.bashaw@mymail.champlain.edu)| NET-330 

Simple Network - Hardware Lab
In class, working in groups, we will build the following
Note: we were both not in this class the past week, so we are going to complete this lab through packet tracer:
 



Equipment:
1841 router will be an 1841 router!
2960 switches can be small Netgear switches for simplicity
Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 




Connections
1. Use ethernet cables to connect gear
use Ethernet ports on the 1841 (and not the Serial ports)
2. Console into the 1841 using a USB console cable and Putty:
Plug serial console cable (light blue) into USB port on Workstation
Open Device Manager to see what COM port it is using:
Connect cable to console port (also light blue) on router
Power on switch (plug it in if not already running)
Open Putty on Workstation
Under Connection - Go to Serial and enter the following
Serial Line to Connect: COM port from Step 2
Bits per sec    :  9600 
Data bits       :     8 
Parity          :  none 
Stop bits       :     1 
Flow control    :  none
Under Session - Select Serial and change the COM port to the # from Step 2:
Click Open - Hit Enter and you should have access!
3. Subnet for Foster is 192.168.3.0/24 | 192.168.3.1/24
Subnet for Skiff is 192.168.1.0/24 | 192.168.1.1/24
Control shift 6 to reset cmd prompt
Turn on the router:

Commands for tech journal above^ to turn on router because, the router is not automatically on like the switches. 
4. Configure appropriate IP's on the router FastEthernet Interfaces
5  Configure appropriate IP's on the Laptop and server (Use Bootable Kali - see below)*
6. Ping server from laptop








Take notes for your tech journal - we will be consoling into Cisco gear often!
Submit: screenshot of successful ping
 Router configuration: FastEthernet 0/0 is Skiff 
FastEthernet 0/1 is Foster: 


Successful ping from Skiff server to CNCS router:






Successful ping from Foster Laptop to CNCS router:



Practice Saving Router config
1. Go back to Real-Time mode (clock)
2. From Router: Config Tab: Save NVRAM
3. Power Off Router- use power button 
4. Power back on - Check router config to make sure Interface IP's are still there
Booting Classroom NUCS to Kali Linux
Plug the USB Thumbdrive into the powered off workstation
Hit the F10 key during the NUC Splash Screen
From the Boot Menu – Select UEFI Vendor Product Code 2
Select “Live System (amd64)” (first option) from the menu
That will take you into a Live Kali Linux desktop
If needed:
Username: kali
Password: kali

DELIVERABLE:

Screenshot of Laptop pinging server:
![image](https://github.com/user-attachments/assets/e44199f9-cbeb-4dc8-af0f-a48a9a747003)





NOTES: On the Kali Liveboot, utilizing the USB boot is easy. You install the image to the drive via Rufus or any other imager such as Balena Etcher, and run the liveboot option. This runs the image off of the storage device you have the image on (in my case, a USB flash drive) and it utilizes system resources to run the image without installing it natively on the device.

One thing to note regarding pinging the devices on the network is that sometimes the first ping will fail. Re-pinging the server from the laptop in my case fixed the issue and all pings were successful.

Overall this was an easy throwback to prior knowledge, where we utilized basic hardware simulation on Packet Tracer.
