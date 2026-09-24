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

## 9/3/26 Lab 02

* ad01-hazel

> set new administrator password

> changed network configuration

> network set to private

> set time to UTC-5:00

> set hostname

> installed Active Directory Domain Services on server manager

> restarted destination server

> promote ad01-hazel to domain controller

> create forest hazel.local

> set DSRM password

> used DNS manager forward lookup in server manager to add new host with fw01-hazel ip and associated PTR

> added new reverse primary lookup zone in server manager for 10.0.5.0/24 network

> applied new PTR by unchecking and checking update PTR under fw01 under hazel.local to create fw01-hazel and ad01-hazel in reverse lookup zone

> created domain user hazel.likhite-adm

> added hazel.likhite-adm to domain admins group

> created regular ad user hazel.likhite 

> added user descriptions to both users


* wks01-hazel

> set DNS to ad01-hazel

> add wks01-hazel to hazel.local under system properties 

> signed in as other user hazel.likhite@hazel (regular AD user hazel.likhite)

## 9/12/26 Lab 03

* dhcp01-hazel

> password recovery using rw init=/bin/sh

> set network address, default gateway, DNS server, search domain, and hostname

> created user and added to 'wheel' group

* ad01-hazel

> added A and PTR record to AD for dhcp01-hazel resolution

## 9/18/26 Lab 04

* dhcp01-hazel

> installed dhcp-server

> copied /etc/dhcp/dhcpd.conf to /etc/dhcp/dhcpd.conf.bak

> appended DHCP network configuration to dhcpd.conf

       subnet 10.0.5.0 netmask 255.255.255.0 {
              option routers 10.0.5.2;
              option subnet-mask 255.255.255.0;
              option domain-name "hazel.local";
              option domain-name-servers 10.0.5.5;
              range 10.0.5.101 10.0.5.125;
       }
> restarted dhcpd service with systemctl

> enabled dhcpd on system boot

> added DHCP service to firewalld permanently 

> appended DHCP lease times to dhcpd.conf

              default-lease-time 3600;
              max-lease-time 14400;

> restarted dhcpd and confirmed dhcpd service status with systemctl


* wks01-hazel


> enabled DHCP to receive IPv4 address from dhcp01-hazel

## 9/24/26 Lab 05

* ad01-hazel

> added new OU SYS255

> added sub-OUs Accounts, Computers, Groups to OU SYS255

> created users alice, bob, and charlie in Accounts

> moved wks01-hazel to SYS255>Computers

> created new group in Groups named custom-desktop and added alice and bob

> create group policy unit named sys255-desktop

> added custom-desktop group and domain computers to sys255-desktop

> denied applying group policy for domain computers under advanced delegation

> edited sys255-desktop policy under computer-config>policies>administrative>desktop to remove recycling bin

> created new group policy unit named DisableLastLogin, added domain computers, removed administrators

> edited DisableLastLogin policy under user-config>windows>security>local-policy>security-options to remove interactive logon last signed-in




       
       




