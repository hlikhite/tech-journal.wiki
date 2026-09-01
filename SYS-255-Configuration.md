This wiki section exists as a documentation of my lab configuration in SYS-255 at Champlain College.

## 8/28/26 Lab 01

* fw01-hazel
> fw01-hazel (10.0.17.105/24) connected from 0/0 to the upstream gateway (10.0.17.2/24).

> fw01-hazel (10.0.5.2/24) connected from 0/1 to my LAN.

> No DHCP, IPv6, or HTTP (80)

> connected to the pfsense GUI

> added hostname (fw01-hazel), domain (hazel.local), and DNS (8.8.8.8) to fw01-hazel

> disabled RFC1918 network restriction 

> set root password

> verified configuration via pinging IP and domain names

* wks01-hazel

> wks01-hazel set hostname to wks01-hazel

> created -loc administrative user in lusrmgr.msc

> set static IP (10.0.5.100/24), default gateway (10.0.5.2/24), and DNS (10.0.5.2/24) on wks01-hazel

> verified configuration via ping, tracert, nslookup, ipconfig /all

