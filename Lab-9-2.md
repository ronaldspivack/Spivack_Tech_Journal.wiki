Configuring OSPF involves enabling it on the router and, declaring which of the directly connected networks should be advertised, and in which area

Enter CLI mode on the router and enter commands
* enable
* config terminal
* router ospf 1
* network [net addr] [wildcard mask] area #
* Repeat for each network directly connected to the router
* Repeat for each router in network



Use the "show ip ospf neighbor" command in administrator mode to check OSPF neighbors
Use "show ip route ospf" to see only OSPF routes in a table


No issues or troubleshooting needed for this lab