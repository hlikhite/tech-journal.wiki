This wiki section exists as a documentation of my lab configuration in SYS-255 at Champlain College.

## 8/28/26 Lab 01

* fw01-hazel

> cable fw01-hazel 0/0 to SYS-255-01-WAN 

> cable fw01-hazel 0/1 to SYS-255-01-LAN-hazel.likhite 

> Assign network interfaces and verify MAC addresses

> set fw01-hazel interface 0/0 to 10.0.17.105/24 connected to the upstream gateway 10.0.17.2/24

> No VLAN, DHCP, IPv6, or HTTP (80)

> set fw01-hazel interface 0/1 IP to 10.0.5.2/24 connected from 0/1 to my LAN

> No DHCP, DHCPv6, upstream, IPv6, or HTTP (80)

> In pfsense GUI

> added hostname (fw01-hazel), domain (hazel.local), and DNS (8.8.8.8) to fw01-hazel

> disabled RFC1918 network restriction 

> set root password

> verified configuration via pinging IP and domain names

* wks01-hazel

> cable wks01-hazel to SYS-255-01-LAN-hazel.likhite

> wks01-hazel set hostname to wks01-hazel under file-explorer -> this-pc -> properties -> change-settings -> rename -> wks01-hazel

> created -loc administrative user in lusrmgr.msc

> set static IP (10.0.5.100/24), default gateway (10.0.5.2/24), and DNS (10.0.5.2/24) on wks01-hazel

> verified configuration via ping, tracert, nslookup, ipconfig /all

> connected to fw01-hazel via 10.0.5.2 in browser

## 9/3/26 Lab 02

* ad01-hazel

> cabled to SYS-255-LAN-hazel.likhite

> set new administrator password

> changed network configuration to 10.0.5.5/24

> DNS and gateway set to fw01-hazel

> network set to discoverable

> set time to UTC-5:00

> set hostname to ad01-hazel

> verified configuration via ping, tracert, nslookup, ipconfig /all

> installed Active Directory Domain Services on server manager manage>add-roles-and-features

> restarted destination server

> promote ad01-hazel to domain controller

> create forest hazel.local

> set DSRM password

> restart and login as default domain admin

> open DNS manager from server manager -> DNS

> used DNS manager to add forward lookup host (A) in server manager for fw01-hazel under foward-lookup -> hazel.local

> select update associated PTR

> FQDN is fw01-hazel.hazel.local 

> added new reverse primary lookup zone in server manager for the 10.0.5.0/24 network

> update PTR records by unchecking and rechecking update PTR checkbox

> verify fw01-hazel and ad01-hazel PTR are in 50.0.10 reverse lookup zone

> go to server manager -> AD DS -> Active Directory Users and Computers

> created domain admin user hazel.likhite-adm under hazel.local

> added hazel.likhite-adm to domain admins group

> created regular ad user hazel.likhite under hazel.local

> added user descriptions to both users


* wks01-hazel

> set DNS to ad01-hazel

> add wks01-hazel to hazel.local domain under control panel -> system and security -> system -> system properties

> restarted wks01-hazel

> signed in as other user hazel.likhite@hazel (regular AD user hazel.likhite)

> check for wks01-hazel PTR record on ad01-hazel

> test nslookup for hostname-to-ip and ip-to-hostname to verify

## 9/12/26 Lab 03

* dhcp01-hazel

> password recovery using rw init=/bin/sh
* dhcp01-hazel

> cabled dhcp01-hazel to SYS-255-LAN-hazel.likhite

> opened nmtui 

> set static IPv4 10.0.5.3/24

> set gateway to fw01-hazel

> set DNS ad01-hazel

> set search domain to hazel.local

> set hostname to dhcp01-hazel

> created user and added to 'wheel' group

* ad01-hazel

> added A and PTR record to AD for dhcp01-hazel resolution

> add user hazel 

> added hazel to 'wheel' administrative group

> verify domain resolution by pinging ad01-hazel domain on dhcp01-hazel 

> verify domain resolution by pinging dhcp01-hazel on ad01-hazel

## 9/18/26 Lab 04

* dhcp01-hazel

> ssh on ad01-hazel to dhcp01-hazel

> update repository via sudo dnf update

> installed dhcp-server via sudo dnf install dhcp-server

> copied /etc/dhcp/dhcpd.conf to /etc/dhcp/dhcpd.conf.bak

> open root shell and appended DHCP network configuration to dhcpd.conf

```
subnet 10.0.5.0 netmask 255.255.255.0 {
          option routers 10.0.5.2;
          option subnet-mask 255.255.255.0;
          option domain-name "hazel.local";
          option domain-name-servers 10.0.5.5;
          range 10.0.5.101 10.0.5.125;
} 
```
> start dhcpd service with systemctl start dhcpd

> check dhcp service status with systemctl status dhcpd

> enabled dhcpd on system boot with systemctl enable dhcpd

> added dhcp service service to firewalld permanently with firewall-cmd --add --service=dhcp --permanent

> reload dhcp service with firewall-cmd --reload

> verify services list cockpit, dhcp, dhcpv6-client, and ssh with firewall-cmd --list-all

> appended DHCP lease times to dhcpd.conf

              default-lease-time 3600;
              max-lease-time 14400;

> restart dhcpd again and confirmed dhcpd service status


* wks01-hazel

> enabled DHCP to receive IPv4 address from dhcp01-hazel

> verified configuration with ipconfig /all

## 9/24/26 Lab 05

* ad01-hazel

> added new OU called SYS255 under hazel.local in Active Directory User and Computers

> added the sub-OUs Accounts, Computers, Groups to OU SYS255

> created users alice, bob, and charlie in Accounts

> moved wks01-hazel from hazel.local\Computers to OU SYS255\Computers

> created new global security group in SYS-255\Groups named custom-desktop and added alice and bob

> create group policy object named sys255-desktop linked to hazel.local\SYS-255 in server-manager -> tools -> group-policy-management

> edit sys-255 computers gpo

> added custom-desktop group and domain computers to sys255-desktop security filter

> removed authenticated users from sys255-desktop security filter

> check deny group policy for domain computers under advanced -> delegation for sys255-computers gpo

> edited sys255-desktop policy under user-config -> policies -> administrative -> desktop to remove recycling bin

> created new group policy unit named DisableLastLogin to disable viewing last login

> added domain computers and removed administrators from DisableLastLogin gpo

> edited DisableLastLogin policy under computer-config -> windows-settings -> security-settings -> local-policies -> security-options to enable remove interactive logon last signed-in

* wks01-hazel

> login as alice to confirm trash can gpo

> login as hazel.likhite-adm

> open powershell as an administrator

> update gpo policy for wks01-hazel with gpupdate /force

> checked active gpo policy for wks01-hazel with gpresult /scope computer /r

> logout to verify last user logon is unavailable

## 10/11/26 Lab 06

* fs01-hazel

> snapshot

> cabled to hazel-LAN

> changed local administrator user default password

> created local administrator user hazel

> changed hostname to fs01-hazel

> joined hazel.local domain

> set network address to static 10.0.5.8/24, DNS, default gateway

* ad02-hazel

> added parent and child features: remote server administration tools -> role administration tools -> file services tools -> file server resource manager tools

> added fs01-hazel to server list under all servers

> added OU SYS-255 with sub-OUs users, computers, groups

> added group sales-users to group sub-OU

> added standard domain users alice and bob to sub-OU users

> added alice to sales-users group

> installed parent and child roles file and storage services -> file server + file server resource manager to fs01-hazel

* fs01-hazel

> ran 'netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes' to open firewall for managing file server

* ad02-hazel

> connect to fs01-hazel via files and storage services -> servers -> file server resource manager 

> created SMB quick share 'Sales' on fs01-hazel default location with local path C:\Share\Sales and remote path \\fs01-hazel\Sales

> allow full control to Sales group and no permissions to everyone else

> create GPO under SYS-255 named 'Map S:\\ to FS01\Sales'

> Link GPO to users group

> edit GPO user config -> preferences -> windows setting -> drive maps

> add create new mapped drive

> under general create \\fs01-hazel\Sales drive S with reconnect enabled

> under common enable item level targeting and assign security group target to sales-users group

> update policy on wks02-hazel with gpupdate /force


## 10/26/26 Lab 07 

* web01-hazel

> pregame snap

> cabled to hazel-LAN

> created hazel user and added to wheel group

> set hostname to web01-hazel

> set ip to 10.0.5.10/24

> set gateway to 10.0.5.2

> set DNS to 10.0.5.6

> set domain to hazel.local

> disabled root user in /etc/ssh/sshd_config.d/01-permitrootlogin.conf

> update with sudo dnf upgrade

> dhcp02-hazel accidentally issued address so web01-hazel has two addresses. removed extra via sudo ip addr del 10.0.5.157/24 dev ens18 && sudo systemctl restart NetworkManager
       
> connect to web01-hazel via ad02-hazel

> add HTTP and HTTPS to firewall permanently and reload service via firewall-cmd --add-service=http --add-service=https --permanent && firewall-cmd --reload

> install httpd with sudo dnf install httpd

> enable and start httpd with systemctl enable httpd && systemctl start httpd

> added index.html to /var/www/html/ with welcome message

> installed php with sudo dnf install php

> installed libraries for AD compatibility with sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd

> joined ad via sudo realm join --user=hazel.likhite-adm@HAZEL.LOCAL hazel.local

## 11/1/26 Lab 08

* web01-hazel

> installed tree with sudo yum install tree

> installed nmap with sudo dnf install nmap

## 11/14/26 Lab 09

This lab takes place after my assessment. The assessment changes are documented by the HugoBlog.sh, JoinAD-Redhat.sh, and SetupAssessment.sh bash scripts in this repository. They were run on the new blog01-hazel. web01-hazel is gone.

* ad02-hazel

> created user charlie in the new badpeople group with command(s) New-ADUser charlie; New-ADGroup badpeople; Add-ADGroupMember badpeople charlie




