This wiki section exists as a documentation of my notes (and other miscellaneous things) in SYS-255 at Champlain College.

## Week 6 Assessment Prep

As a form of studying, I created a game plan that contains the most efficient steps I need to take to complete my upcoming assessment. This game plan was designed from a combination of my current VM network, the weekly lab instructions, and documentation I created in my tech journal.

Step 0:

> Snapshot ALL devices


### Step 1: Setup Firewall/Router FW01-HAZEL

> cable fw01-hazel 0/0 to SYS-255-01-WAN 

> cable fw01-hazel 0/1 to SYS-255-01-LAN-hazel.likhite 

> select option 1 Assign network interfaces 0/0 and 0/1

> double check MAC addresses for interfaces

> select option 2 to set interface IPs

> set fw01-hazel interface 0/0 to 10.0.17.105/24 connected to the upstream gateway 10.0.17.2/24

> No VLAN, DHCP, IPv6, or HTTP (80)

> set fw01-hazel interface 0/1 IP to 10.0.5.2/24 connected from 0/1 to my LAN

> No DHCP, DHCPv6, upstream, IPv6, or HTTP (80)


### Step 2: Connect AD01 to the internet

> cable ad01-hazel to SYS-255-LAN-hazel.likhite

> set new administrator password

> change network configuration to 10.0.5.5/24

> DNS and gateway set to fw01-hazel

> network set to discoverable

> set time to UTC-5:00

> set hostname to ad01-hazel

> reboot ad01-hazel

> verify configuration via ping, tracert, nslookup, ipconfig /all


### Step 3: Finish configuring FW01 via PFSense on AD01

> connect to pfsense GUI on ad01-hazel

> add hostname (fw01-hazel), domain (hazel.local), and DNS (8.8.8.8) to fw01-hazel

> disable RFC1918 network restriction 

> set root password

> verify connection to the internet by pinging IPs and domain names on both fw01-hazel and ad01-hazel


### Step 4: Setup AD DS

> install Active Directory Domain Services on server manager -> manage -> add-roles-and-features

> choose the restart destination server option

> promote ad01-hazel to domain controller

> create forest hazel.local

> set DSRM password

> restart and login as default domain admin

> open DNS manager from server manager -> DNS

> used DNS manager to add forward lookup host (A) in server manager for fw01-hazel under forward-lookup -> hazel.local

> select update associated PTR

> FQDN is fw01-hazel.hazel.local 

> apply

> added new reverse primary lookup zone in server manager for the 10.0.5.0/24 network

> update PTR records by unchecking and rechecking update PTR checkbox

> verify fw01-hazel and ad01-hazel PTR are in 50.0.10 reverse lookup zone

> go to server manager -> AD DS -> Active Directory Users and Computers

> created domain admin user hazel.likhite-adm under hazel.local

> added hazel.likhite-adm to domain admins group

> created regular AD user hazel.likhite under hazel.local

> added user descriptions to both users


### Step 5: Setup DHCP01

> cable dhcp01-hazel to SYS-255-LAN-hazel.likhite

> recover password using rw init=/bin/sh

> reboot with /sbin/reboot -f

> open nmtui 

> set static IPv4 10.0.5.3/24

> set gateway to fw01-hazel

> set DNS ad01-hazel

> set search domain to hazel.local

> set hostname to dhcp01-hazel

> add user hazel to dhcp01-hazel

> add hazel to 'wheel' administrative group

> verify domain resolution by pinging ad01-hazel domain on dhcp01-hazel 

> verify domain resolution by pinging dhcp01-hazel on ad01-hazel

Note: may need to manually add A and PTR record to ad01-hazel for dhcp01-hazel resolution

### Step 6: Setup DHCP

> ssh on ad01-hazel to dhcp01-hazel

> update repository via sudo dnf update

> install dhcp-server via sudo dnf install dhcp-server

> copy /etc/dhcp/dhcpd.conf to /etc/dhcp/dhcpd.conf.bak

> open root shell and append DHCP network configuration to dhcpd.conf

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

> enable dhcpd on system boot with systemctl enable dhcpd

> add dhcp service service to firewalld permanently with firewall-cmd --add-service=dhcp --permanent

> reload dhcp service with firewall-cmd --reload

> verify services list cockpit, dhcp, dhcpv6-client, and ssh with firewall-cmd --list-all

> append DHCP lease times to dhcpd.conf

              default-lease-time 3600;
              max-lease-time 14400;

> restart dhcpd again and confirm dhcpd service status


### Step 7: Setup WKS01

> cable wks01-hazel to SYS-255-01-LAN-hazel.likhite

> wks01-hazel set hostname to wks01-hazel under file-explorer -> this-pc -> properties -> change-settings -> rename -> wks01-hazel

> create -loc administrative user in lusrmgr.msc

> enable DHCP

> make sure DNS is set to ad01-hazel

> verify configuration with ipconfig /all

> add wks01-hazel to hazel.local domain under control panel -> system and security -> system -> system properties

> restart wks01-hazel

> verify AD DS via ping, tracert, nslookup, ipconfig /all


### Setting up an OU Example

> on ad01-hazel add new OU called SYS255 under hazel.local in Active Directory User and Computers

> add sub-OUs Accounts, Computers, Groups to OU SYS255

> create users alice, bob, and charlie in Accounts

> move wks01-hazel from hazel.local\Computers to OU SYS255\Computers


### Creating GPOs Example

> create new global security group in OU SYS-255\Groups named custom-desktop and added alice and bob

> create group policy object named sys255-desktop linked to hazel.local\SYS-255 in server-manager -> tools -> group-policy-management

> edit sys-255 computers gpo

> add custom-desktop group and domain computers to sys255-desktop security filter

> remove authenticated users from sys255-desktop security filter

> check deny group policy for domain computers under advanced -> delegation for sys255-computers gpo

> edit sys255-desktop policy under user-config -> policies -> administrative -> desktop to remove recycling bin

> create new group policy unit named DisableLastLogin to disable viewing last login

> add domain computers and removed administrators from DisableLastLogin GPO

> edit DisableLastLogin policy under computer-config -> windows-settings -> security-settings -> local-policies -> security-options to enable remove interactive logon last signed-in


### Verifying GPOs Example

> login as alice to confirm trash can GPO

> login as hazel.likhite-adm

> open powershell as an administrator

> update gpo policy for wks01-hazel with gpupdate /force

> checked active gpo policy for wks01-hazel with gpresult /scope computer /r

> logout to verify last user logon is unavailable

### Topology Goal

<img width="954" height="706" alt="SYS255-Topology-HLIKHITE" src="https://github.com/user-attachments/assets/20f67f4f-8ea8-4b3f-b90e-50fcce1b165d" />
