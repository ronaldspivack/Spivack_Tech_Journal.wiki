# Lab 2-2
Used Wireshark to view MAC addresses while pinging. No problems with this lab.

Command iprouteshow in linux to find dns


### What is a MAC address and what are its components?
A unique identifier permanently assigned to your network device's hardware, made up of 12 hex digits separated by colons (example: A1:B2:C3:D4:E5:F6). The first half identifies the manufacturer, and the second half is the specific device number.

### How to get a MAC address?
Command Prompt > ipconfig /all > "Physical Address."

### What is Wireshark and how to use it?
A program that captures and displays all the data packets traveling through your network. Install it, select your network interface, click the blue shark fin to start capturing, and you'll see live network traffic appear in rows.

### How to find a protocol in Wireshark?
Type the protocol name (like "http" or "dns") into the filter bar at the top and press Enter to show only packets using that protocol. You can also look at the "Protocol" column in the packet list to see what protocol each packet is using.