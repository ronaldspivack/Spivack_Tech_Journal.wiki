# OSI Model
## Open Systems Interconnection (OSI) is a network protocol framework that uses 7 layers. The 7 layers define the different stages that data must go through to travel from one device to another over a network

* 7 Application
> * Data the computer is sending or receiving
* 6 Presentation
> * Compression, encryption, encoding
* 5 Session
> * Set up and teardown
> * Timer
> * Tracking number
* 4 Transport
> * Port numbers
> > * 80 - http
> > * 25 - smtp email
> > * 22 - ssh
* 3 Network
> * IP address
* 2 Data link
> * Network Interface Connector (NIC)
> * Defines how packets get onto the media
> * When it's safe to send
> * Recipient ready to receive
* 1 Physical
> * Network sending
> > * Copper wires - electrical
> > * Fiber optic - light
> > * Radio waves

This type of model is important because it provides a visual description of what's going on and makes problems easier to narrow down and solve. We use this method because using one protocol for all data transmission is inefficient because things change like wireless to wired or IPv4 to IPv6. It also helps people to manage the complexity of networking.

### Encapsulation
* Protocol info is appended or prepended to the data we send
* Devices inspect and may change the relevant header for that protocol/layer
> * Data:     What time is it?
> * Layer 3: ip address or identifier of sender and receiver
> * Layer 2: mac address of current (source) and next hop (destination)
