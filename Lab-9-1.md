Add an entry for configuring RIPv2 on Cisco
Configuring RIP involves enabling it on the router and, declaring which of the directly connected networks should be advertised

Enter CLI mode on the router and enter commands
* enable
* config terminal
* router rip
* version 2
* network X.X.X.X
* Repeat for each network directly connected to the router
* Repeat for each router in network

No issues or troubleshooting needed