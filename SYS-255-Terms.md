This wiki section exists as a documentation of my terms in SYS-255 at Champlain College.

## 8/28/26 Lab01 Terms
### Traceroute

Traceroute (or Tracert) is a tool used to trace the path of a packet moving within and outside of a network by sending incrementing TTL (Time-To-Live) ICMP echo requests until it reaches its destination. It records the IP address of each received ICMP time exceeded reply to trace the path to the destination and count the number of hops it takes before its destination. Its use cases can range from troubleshooting network issues (like a misconfigured firewall) to simply mapping an existing network topology.

     tracert. (2024, November 1). Microsoft. https://learn.microsoft.com/en-us/windows-server/ 

          administration/windows-commands/tracert 

     What is Traceroute: What Does it Do & How Does It Work? (2025, July 23). Geeksforgeeks.org. 

          https://www.geeksforgeeks.org/computer-networks/what-is-traceroute/ 


### Pfsense

Pfsense is an open-source software built for FreeBSD. It was created by Netgate and licensed under Apache-2.0 and is based on another open-source project called m0n0wall. It was developed to manage firewall and routing functions on a router. It is often implemented at small businesses because it is an easy to use, cost-effective, and low-resource alternative to the paid proprietary equivalents and features almost all of the same tools (ACLs, NAT, VPN, traffic shaping, web interface, etc).



    Complete OS Guide: pfSense How It Works, Orientation and Curiosities. (2025, September 4). 

         linuxmind.dev. https://linuxmind.dev/2025/09/04/ 

         complete-os-guide-pfsense-how-it-works-orientation-and-curiosities/ 

    Netgate Documentation. (n.d.). Netgate docs. Retrieved August 28, 2026, from 

         https://docs.netgate.com/pfsense/en/latest/general/index.html 

    Unleashing the Power of pfSense: Benefits and Uses for Networking Excellence. (2025, January 26). 

         techexpress systems. https://techexpress.ca/ 

         unleashing-the-power-of-pfsense-benefits-and-uses-for-networking-excellence/ 


    

### Domain Name System (DNS)

DNS is a hierarchical translation service that maps human-readable addresses to IP addresses. When your computer needs to translate a human-readable address, it will contact its DNS provider. The DNS provider will contact one of the 13 existing root name servers, which stores all the the top-level domains servers IP addresses like '.com', '.org', or '.net'. Then your DNS provider contacts the aligning top-level domain's authoritative server, which points it to the specific authoritative server the mapped address is stored on. Finally your provider will contact that service to receive the mapped IP address, and send it back to your device.

This process might seem a bit over-complicated, but without this process the internet wouldn't exist as it is today. You would have to memorize every single IP address, almost like trying to remember the phone number of everyone you've ever met without a phonebook. 

     China, C. R., & Goodwin, M. (2025, November 4). What is DNS (Domain Name System)? IBM. 

          https://www.ibm.com/think/topics/dns 


## 9/5/26 Lab02 Terms
### DNS Zones

There are two types of DNS Lookup Zones: Forward and Reverse. Forward Lookup Zones map domain names to IP addresses and Reverse Lookup Zones map IP addresses to domain names. You can utilize this feature in a local or wide area network to set up naming schemes for different devices in order to easily connect to them by their hostname. The forward and reverse lookup zones rely on A and PTR records that can be configured within a custom DNS server or a network's Active Directory.


     ITU Online IT Training. (2026, May 30). DNS Forward Lookup Zones: How They Work and Configuration 

          Tips. ITU. https://www.ituonline.com/blogs/ 

          dns-forward-lookup-zones-how-they-work-and-configuration-tips/ 

     Kardashevsky, C. (2026, May 3). Active Directory Integrated DNS Zones: Explained. TheITBros.com. 

          https://theitbros.com/active-directory-integrated-dns-zone/ 

     Microsoft. (2025, March 24). DNS zones. Microsoft. https://learn.microsoft.com/en-us/windows-server/ 

          networking/dns/zone-types 

### Domain Controller

Domain Controllers are servers used to handle authentication and authorization requests from devices, users, and groups within an Active Directory forest and domain. This is especially helpful for large organizations that have multiple physical locations within a wide area network because all the domain information contained in the Active Directory, like user account names and passwords, is duplicated from Domain Controller to Domain Controller across each local network in the wide area network.

     Szentgyorgyi-Siklosi, A. (2025, April 2). What is a Domain Controller? A Complete Guide. Lepide. 

          https://www.lepide.com/blog/what-is-a-domain-controller/ 

     The Windows Club. (2025, October 17). How to configure Domain Controller in Windows Server step by 

          step. https://www.thewindowsclub.com/configure-domain-controller-in-windows-server 

### Domain Admin

A Domain Admin is a highly-privileged user that can make changes across a domain. This is particularly useful for large organizations with multiple physical locations because unlike a local administrator, a domain administrator can make changes to different local area networks in the wide area network without traveling to the physical location. Because domain administrators have so much power, the best practice is to only grant Domain Admin user accounts to people who require the privilege to do their job. If a bad actor were to get control of the account they could cause catastrophic damage. 

     Altun, S. T. (2026, March 30). What is a Domain Admin? Forestall. https://forestall.io/ 

          identity-glossary/what-is-a-domain-admin 

     Danielson, L. (2026, March 24). What are Domain Admin Groups? Huntress. https://www.huntress.com/ 

          cybersecurity-101/topic/domain-admin-groups 

     Dot Com Technologies. (2026, May 2). Local Admin vs. Domain Admin: What's the Difference and Why It 

          Matters. https://www.dotcomtek.com/it-guides/local-admin-vs-domain-admin/ 

## 8/28/26 Lab03 Terms

### Man

Man is a Linux command used to access the manual pages of different commands, configuration files, formats, functions, software, and more. Each man page is created by the developer of the tool, which makes the page often an incredibly accurate and reliable source of information. The most common use case for the manual is to check what a command does and any flags you can add to the command to modify it. For example, ‘man grep’ would open the command grep’s man page.

     GeeksForGeeks. (2025, July 12). How to Read Manual Pages in Linux | man Command. 

          https://www.geeksforgeeks.org/linux-unix/man-command-in-linux-with-examples/ 

### Grep

Grep is a Linux command used to filter out all but lines that contain a specific matching pattern or phrase from something like a file or another command’s output, similar to using ctrl+F to search a webpage. Without the existence of grep, any long piece of data would be nearly impossible to read inside the terminal, or at least a major headache. Instead you can pipe a file or command into grep and it will print out only the lines related to the search term.

     GeeksForGeeks. (2025, November 3). grep command in Unix/Linux. https://www.geeksforgeeks.org/ 

          linux-unix/grep-command-in-unixlinux/ 

### Journalctl

Journalctl is a Linux command to view and analyze kernel messages, boot logs, system services, and application logs. Journalctl is most commonly used when troubleshooting to investigate where the root of an error, like a driver incompatibility, is occurring. For example, let's say I wanted to look at Journalctl’s log output to investigate why my wifi card isn’t working. I can filter the output of journalctl by piping it into grep to only print lines related to my wifi card (wlp4s0) with the command ‘journalctl | grep wlp4s0’. Then I can read over the logs directly associated with the device to investigate the issue.

     GeeksForGeeks. (2026, May 2). journalctl Command in Linux. https://www.geeksforgeeks.org/linux-unix/ 

          journalctl-command-in-linux-with-examples/ 

## 8/28/26 Lab04 Terms

### DORA

**DORA** is the four-step order of communication used in DHCP when a device requests an IP address on a network.

**Discover**
    • When a client joins a network, it will send out a DHCP Discover broadcast packet over port 68 to find and request an IP address from the DHCP server (or servers). The client will include information like the message type (discover), a transaction ID, its MAC address, hostname, operating system, and parameters to specify what other information it needs (subnet mask, default gateway, DNS, domain name, etc.)

**Offer**
    • After the Discover broadcast is received by a DHCP server, it will select the next open IP address from a predefined range, and send back a DHCP Offer packet over port 67 to the MAC address of the client. The DHCP server will include information like the message type (offer), the transaction ID, its own MAC and IP addresses, the offered IP address and lease duration, the requested parameters (subnet mask, default gateway, etc.)

**Request**
    • When the client receives a DHCP Offer, in order to accept the offered address and lease duration, it will send all DHCP servers a DHCP Request broadcast over port 68 to confirm the selected lease. The client will include information like the message type (request), the transaction ID, the client’s MAC address, the offered IP address and lease duration, the client’s hostname, and the accepted DHCP server’s IP address

**Acknowledgement**
    • After receiving the confirmation from the client, the DHCP server  whose lease was accepted will send a DHCPACK packet to the client over port 67 to acknowledge that it received the acceptance and reserved the IP address for that device. The packet will include information like the message type (ack), the transaction ID, and reiterate information like the server’s IP address, the client’s lease duration, and the requested parameters.

     GeeksForGeeks. (2026, April 29). Dynamic Host Configuration Protocol (DHCP). 

          https://www.geeksforgeeks.org/computer-networks/dynamic-host-configuration-protocol-dhcp/ 

     GeeksForGeeks. (2025, July 23). How DORA Works? https://www.geeksforgeeks.org/computer-networks/ 

          how-dora-works/ 

### DHCP Renewal

The DHCP renewal process is the process of ending an existing DHCP lease early, then requesting a new one. You may do this after changing your DHCP server configuration, or during troubleshooting if you are trying to rule out problems that could be associated with a host’s current IP address

In Windows, you would do this with the commands:
```cmd
ipconfig /release
```
```cmd
ipconfig /renew
```

In Linux the command varies package-to-package:

```bash
sudo dhclient -r interface && sudo dhclient interface
```
```bash
sudo dhcpcd -k interface && sudo dhcpcd -n interface
```
```bash
sudo nmcli device disconnect interface && sudo nmcli device connect interface
```
***

     
     Buzdar, B. (n.d.). How to Release and Renew a DHCP Lease in Windows. FAQforge. Retrieved September 

          19, 2026, from https://www.faqforge.com/windows/release-renew-dhcp-lease-windows/ 

     LinuxVox. (n.d.). Linux Renew DHCP Lease: A Comprehensive Guide. Retrieved September 7, 2026, from 

          https://linuxvox.com/blog/linux-renew-dhcp-lease/#using-nmcli 

### DHCP Reservation

A DHCP reservation is a configuration added to your DHCP server to reserve an IP address for assignment to one particular device’s MAC address. Whenever that device comes onto the network, it will be assigned that specific IP address. No other device will be assigned the IP address.

This term stuck out to me because it seems like it would be susceptible to a MAC spoofing attack. If someone got access to the network, they could read the DHCP traffic, discover the reservation, and try spoofing the MAC address of the device with a reserved address in order to get past a firewall.

     Kardashevsky, C. (2026, April 23). How to Create an IP Address Reservation on Windows Server DHCP. 

          TheITBros.com. https://theitbros.com/reserve-ip-address-dhcp/ 


## 10/11/26 Lab06 Terms
### Server Message Block (SMB)

Server Message Block is a protocol used to share files and peripherals between different devices over a local network. SMB works by establishing two roles: SMB Server and SMB Client. SMB servers share resources, such as printers, files, and folders, across the network to clients who connect to the server, based on the client’s established access permissions. SMB clients request to connect to those shared resources and make modifications to them. 



     Microsoft. (n.d.). What is SMB File Sharing for Windows and Windows Server? Retrieved October 11, 

          2026, from https://learn.microsoft.com/en-us/windows-server/storage/file-server/ 

          file-server-smb-overview 

### Server Core

Server Core is an installation of Windows Server that removes most services or features that aren't required for the device to function, including the GUI. This is done to reduce the level of resources the device takes up, and reduce the area-of-attack because there are fewer components available to manipulate. Windows Server Core can still run the majority of Windows Server roles without these services or features, and can be managed locally through the CLI, or remotely from another device with a GUI.

     Microsoft. (n.d.). What is the Server Core installation option in Windows Server? Retrieved October 

          11, 2026, from https://learn.microsoft.com/en-us/windows-server/administration/server-core/ 

          what-is-server-core 

     Raghunathan, P. (2026, July 20). What Is Windows Server Core and How Does It Differ from the Full 

          GUI Version? https://unanswered.io/guide/what-is-windows-server-core 

### Universal Naming Convention (UNC)

UNC is a standardized syntax used in Windows to identify and connect to shared network resources, such as files or printers. The syntax establishes the path from the initial server \\ (e.g. \\CompanyServer) and shared directories \ (e.g. \Department) to the target subdirectories or files (e.g. \\CompanyServer\Department\HR\file.txt).


     Letter U Editorial Team. (2024, January 19). Universal Naming Convention (UNC). Network 

          Encyclopedia. https://networkencyclopedia.com/universal-naming-convention-unc/ 

     JASMA. (2026, August 2). Working With the Universal Naming Convention (UNC Path). https://jasma.org/ 

          working-with-the-universal-naming-convention-unc-path.html 