NET-330 | 1/23/25 [Kcmalinda Hlordsz](mailto:kcmalinda.hlordsz@mymail.champlain.edu) [Riley Bashaw](mailto:riley.bashaw@mymail.champlain.edu)
Packet Tracer Review - Class Lab
Open up Packet Tracer and drag the following onto the workspace:
 
 Connections:
1. Use "Straight Through" Cables to connect laptop/server to switches and switches to router (FastEthernet ports on Router) and pay attention to the interfaces you use
2. Subnet for Foster is 192.168.3.0/24 
Subnet for Skiff is 192.168.1.0/24
3. Configure appropriate IP's on the router FastEthernet Interfaces
4. Configure appropriate IP's on the Laptop and server
5. Ping server from laptop
Submit: screenshot of successful ping
 
Traffic Analysis in Packet Tracer
1. Go into "Simulation Mode" in Packet Tracer (stopwatch on lower right)
2. From Laptop - open up "web Browser" on Laptop Desktop
3. Enter the IP address of server and hit "go"
4. Use Capture/Forward to send to packets hop-by-hop
5. Complete the TCP Handshake and the HTTP Request
6. Review Packet Details under the Simulation Panel
SUBMIT: Screenshot of Details of a HTTP packet
Practice Saving Router config
1. Go back to Real-Time mode (clock)
2. From Router: Config Tab: Save NVRAM
3. Power Off Router- use power button on physical tab
4. Power back on
5. Use Fast Forward button to get links back
6. Check router config to make sure Interface IP's are still there



Deliverable 1:


Ping from Laptop to Server


Deliverable 2:

HTTP Packet




Notes:

While completing this lab it was a lot of reviewing upon past experience. I had to recall how to access certain parts of the packet data and how to find HTTP details. Once the ping was finished after pinging the server from the web browser, I was able to get the packet details upon receiving a ping back from the server after the handshake.

Initially, I messed up on the IP address and added an extra “.” however once this was fixed everything was pinging correctly and the request and receive packets were able to be properly sent.

When it comes to pinging, the biggest part is to make sure that subnets are correct and that everything is on the same network/connected properly, which fortunately in this case was a simple setup. Once we get deeper into the labs it will be crucial to make sure when subnetting and setting up networks to have proper connectivity with routers and switches along with proper trunk configs once we dive into VLANs.