Created a network with 3 subnetworks from scratch. No issues run into.

To setup empty router, turn off, add number of ports needed, turn on, enter CLI, enter commands
> * enable
> * configure terminal
for each port added:
> * interface FastEthernet0/0
> * ip address 192.168.1.1 255.255.255.0
> * no shutdown
> * exit