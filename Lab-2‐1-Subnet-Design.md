You can use the following commands to create a VLAN on the switch:

(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)'



Here are some Cisco router/switch commands for configuration and such:

conf t
! Enable the router interface (e.g., GigabitEthernet0/1) for routing
interface GigabitEthernet0/1.130
 encapsulation dot1Q 130
 ip address 10.8.0.1 255.255.255.192
 no shutdown

interface GigabitEthernet0/1.140
 encapsulation dot1Q 140
 ip address 10.8.0.65 255.255.255.192
 no shutdown

interface GigabitEthernet0/1.1
 encapsulation dot1Q 1 native
 ip address 10.8.0.129 255.255.255.0
 no shutdown

interface GigabitEthernet0/1.100
 encapsulation dot1Q 100
 ip address 10.8.1.129 255.255.255.0
 no shutdown

interface GigabitEthernet0/1.110
 encapsulation dot1Q 110
 ip address 10.8.2.129 255.255.128.0
 no shutdown

interface GigabitEthernet0/1.200
 encapsulation dot1Q 200
 ip address 10.8.4.129 255.255.224.0
 no shutdown

interface GigabitEthernet0/1.210
 encapsulation dot1Q 210
 ip address 10.8.8.129 255.255.224.0
 no shutdown


Setting acccess and trunk ports on switch is as easy as changing the setting from either access or trunk, and selecting the desired VLAN ports.




