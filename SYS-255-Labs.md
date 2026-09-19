This wiki section exists as a documentation of my labs in SYS-255 at Champlain College.

## 8/28/26 Lab 01 | Environment Setup
In this lab I created a virtual WAN inside the Champlain College network. I set up a firewall/router (fw01-hazel) using Pfsense and configured it on a connected Windows 10 workstation (wks01-hazel). On the Windows 10 workstation I changed the host name, configured a static IPv4 address, changed the DNS server, and created a local administrative user.

**Troubleshooting:**

I spent a long time troubleshooting the network's connection and DNS resolution to outside of the WAN. At first I thought that my network was configured incorrectly and my firewall wasn't allowing the Windows machine to leave the network. I tried reentering all of the configuration steps, allowing access for the 10.0.5.0 network through an access list, enabling query forwarding, restarting DNS, changing the DNS server to Cloudflare, nslookup in powershell. I even restored the system to its blank state and rebuilt it. Both devices could ping the upstream gateway in the classroom, but not past it, so the issue was likely outside of my network. I contacted our school's cyber support team and they fixed the configuration on their end, which resolved the issue.

[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Notes]]

## 9/3/26 Lab 02 | DNS + ADDS Role
In this lab I setup a Windows 2022 server (ad01-hazel) using Server Manager and Active Directory Domain Services. I made a forest called hazel.local. Then using DNS manager, I created forward and reverse lookup zones on the hazel.local domain to resolve the IPv4 addresses on the local devices from their hostnames. I created a regular domain user (hazel.likhite) and administrator domain user (hazel.likhite-adm) to be used across devices on the network. I also added the workstation (wks01-hazel) to the domain and signed in as the regular domain user.

**Troubleshooting:**

The day after this lab was assigned, I received an email from a classmate asking if I had found a way into the Windows Server (ad01) because the password wasn't working and their troubleshooting attempts had been unsuccessful. After double-checking that the provided password was not working, I contacted the cyber admin team to verify the default password for ad01. They informed me that the VM was still using last year's password. I was able to update my classmate with the correct information, and as a result, enjoyed a very smooth and troubleshooting-free experience when I eventually sat down to complete my lab.

[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Notes]]


## 9/13/26 Lab 03 | Linux

In this lab I added my Rocky Linux DHCP server (dhcp01-hazel) to my network. I added a hostname, static IPv4 address, default gateway, DNS server, and search domain. Then I added an A and PTR record for the DHCP server on my Active Directory (ad01-hazel) to allow for forward and reverse lookups of it by hostname on the local network.

Troubleshooting: The password for root was not updated on proxmox. To reset the root password, I changed the boot parameters by pressing ‘e’ in the GRUB bootloader and appending ‘rw init-/bin/sh’. Then I changed the password once the OS booted using the passwd command. 

     Simpson, S. (2025, May 5). How to Reset a Lost Root Password on Rocky Linux. https://kb.ciq.com/ 

          article/rocky-linux/rl-reset-root-password 


[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Notes]]


## 9/18/26 Lab 04 | DHCP

In this lab I installed and configured my Rocky Linux DHCP server (dhcp01-hazel) to provide IP addresses for end devices on my network. I installed the dhcp-server package, enabled the dhcpd service, then added the dhcp service to firewalld to allow incoming DHCP broadcasts. I modified the dhcpd configuration to provide end devices with an IPv4 address within an assigned address range, the subnet mask, default gateway, domain, DNS server, and a one hour default lease duration with a maximum four hour lease.

**Troubleshooting:**

I did not encounter any issues during this lab.

[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Notes]]