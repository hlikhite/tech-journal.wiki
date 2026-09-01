This wiki section exists as a documentation of my terms in SYS-250 at Champlain College.

## 8/28/26 Lab01 Terms
### Traceroute

Traceroute (or Tracert) is a tool used to trace the path of a packet moving within and outside of a network by sending incrementing TTL (Time-To-Live) ICMP echo requests until it reaches its destination. It records the IP address of each received ICMP time exceeded reply to trace the path to the destination and count the number of hops it takes before its destination. Its use cases can range from troubleshooting network issues (like a misconfigured firewall) to simply mapping an existing network topology.

     tracert. (2024, November 1). Microsoft. https://learn.microsoft.com/en-us/windows-server/ 

          administration/windows-commands/tracert 

     What is Traceroute: What Does it Do & How Does It Work? (2025, July 23). Geeksforgeeks.org. 

          https://www.geeksforgeeks.org/computer-networks/what-is-traceroute/ 


### Pfsense

Pfsense is an open-source software built for FreeBSD. It was created by Netgate and licensed under Apache-2.0 and is based on another open-source project called m0n0wall. It was developed to manage firewall and routing functions on a router. It is often implemented at small businesses because it is an easy to use, cost-effective, and low-resource alternative to the paid proprietary equivalents and features almost all of the same tools (ACLs, NAT, VPN, traffic shaping, web interface, etc).



     Unleashing the Power of pfSense: Benefits and Uses for Networking Excellence. (2025, January 26). 

          techexpress systems. https://techexpress.ca/ 

          unleashing-the-power-of-pfsense-benefits-and-uses-for-networking-excellence/ 

    Netgate Documentation. (n.d.). Netgate docs. Retrieved August 28, 2026, from 

         https://docs.netgate.com/pfsense/en/latest/general/index.html 

    Complete OS Guide: pfSense How It Works, Orientation and Curiosities. (2025, September 4). 

         linuxmind.dev. https://linuxmind.dev/2025/09/04/ 

         complete-os-guide-pfsense-how-it-works-orientation-and-curiosities/ 

### Domain Name System (DNS)

DNS is a hierarchical translation service that maps human-readable addresses to IP addresses. When your computer needs to translate a human-readable address, it will contact its DNS provider. The DNS provider will contact one of the 13 existing root name servers, which stores all the the top-level domains servers IP addresses like '.com', '.org', or '.net'. Then your DNS provider contacts the aligning top-level domain's authoritative server, which points it to the specific authoritative server the mapped address is stored on. Finally your provider will contact that service to receive the mapped IP address, and send it back to your device.

This process might seem a bit over-complicated, but without this process the internet wouldn't exist as it is today. You would have to memorize every single IP address, almost like trying to remember the phone number of everyone you've ever met without a phonebook. 

     China, C. R., & Goodwin, M. (2025, November 4). What is DNS (Domain Name System)? IBM. 

          https://www.ibm.com/think/topics/dns 
