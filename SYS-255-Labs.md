This wiki section exists as a documentation of my labs in SYS-255 at Champlain College.

## 8/28/26 Lab 01.
In this lab I created a virtual WAN inside the Champlain College network. I set up a firewall/router using Pfsense and configured it on a connected Windows 10 machine. On the Windows 10 machine I changed the host name, configured a static IPv4 address, changed the DNS server, and created a local administrative user.

**Troubleshooting:**

I spent a long time troubleshooting the network's connection and DNS resolution to outside of the WAN. At first I thought that my network was configured incorrectly and my firewall wasn't allowing the Windows machine to leave the network. I tried reentering all of the configuration steps, allowing access for the 10.0.5.0 network through an access list, enabling query forwarding, restarting DNS, changing the DNS server to Cloudflare, nslookup in powershell. I even restored the system to its blank state and rebuilt it. Both devices could ping the upstream gateway in the classroom, but not past it, so the issue was likely outside of my network. I contacted our school's cyber support team and they fixed the configuration on their end, which resolved the issue.