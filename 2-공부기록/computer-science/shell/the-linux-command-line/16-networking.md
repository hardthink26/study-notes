- Linux is used to build all sorts of networking systems and appliances, including firewalls, routers, name servers, network-attached storage(NAS) boxes,...
## Examining and Monitoring a Network
### ping
- The `ping`command sends a special network packet called an ICMP ECHO_REQUEST to a specified host. 
- Most network devices receiving this packet will reply to it, allowing the network connection to be verified. 
- Once started, `ping`continues to send packets at a specified interval until it is interrupted. 
	- A properly performing network will exhibit 0 percent packet loss. 
	- A successful "ping" will indicate that the elements of the network are in generally good working order. 
### traceroute
- The `traceroute`program lists all the "hops" network traffic takes to get from the local system to a specified host. 