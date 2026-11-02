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

## 9/25/26 Lab 05 | ADDS and Group Policy

In this lab, I learned about creating group policies in an Active Directory. I created an Organization Unit (OU) for my class (SYS255), then Sub-OUs for Users, Groups, and Computers. I then created and linked Group Policy Objects (GPO) to different OU and sub-OUs to do things like restrict a group's access to the recycling bin or a computer's access to account login history. I applied these different policies to a  user groups containing two of my users, Alice and Bob, and my Windows workstation (wks01-hazel).

**Troubleshooting**

I did not experience any issues in this lab.

**Upcoming Assessment**

On Monday the network I built is going to be wiped clean and I will need to rebuild it by memory within 24 hours as a graded assessment. My plan to prepare for the assessment is:
* Reset my lab manually before the wipe in order to practice rebuilding my entire network
* Update my tech-journal with any information worth reviewing from my self-planned practice attempt and the provided lab instructions
* Get a good night’s sleep
* 1.5x caffeine consumption on the day of the exam

I also built this network topology diagram on SmartDraw to help visualize my network.

<img width="954" height="706" alt="SYS255-Topology-HLIKHITE" src="https://github.com/user-attachments/assets/afb6b310-6443-405e-b3e0-8ac0e1678a54" />




[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Notes]]


[10/11/26 Lab 06](https://github.com/hlikhite/tech-journal/wiki/SYS-255-Configuration#101126-lab-06)



## 10/11/26 Lab 06 | Server Core / Remote Administrator Tools

In this lab, I was given a new Windows Server Core VM (fs01-hazel) to act as a file server for SMB file services across my network. I configured the server's network settings and connected the server to my domain before finishing the file services configuration process from my domain controller using RSAT.

After the last lab, my entire network was wiped and I rebuilt it from scratch during my assessment. As a result, I no longer have my original OUs from previous journal entries. I created a new OU called SYS-255 and added the sub-OUs Users, Computers, and Groups. Then I added the standard domain users Alice and Bob, and a group inside the Group sub-OU called Sales-Users. Alice is a member of the Sales-Users group.

My final assignment in this lab was to learn how to create a GPO that maps the \\fs01-hazel\Sales shared folder to drive S:\ and makes it available to users in the Sales-Users group. Here are the steps I took to do that:

* Enter Group Policy Management on my AD DS server
* Create new GPO named "Map S:\ to \\FS01\Sales" linked to SYS-255 OU
* Right click GPO to edit
* User configuration -> Preferences -> Windows Settings -> Drive Maps
* Right click to create a new Mapped Drive
* Selected the action Create to create a new drive under General
* Set location for new drive to \\fs01-hazel\Sales and drive letter to S under General
* Enabled Item-level targeting and added the security group HAZEL\Sales-Users
* Applied New GPO to wks02-hazel by running gpupdate /force


[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Assignments]]

[[SYS-255-Notes]]


     WindowsOSHUB. (2024, July 8). Mapping Network Drives (Shared Folders) via Group Policy. 

          https://woshub.com/map-network-drives-shared-folders-gpo/ 

## 10/26/26 Lab 07 | Apache
In this lab, I configured my new Rocky Linux webserver web01-hazel. Then I installed httpd and set up a back homepage for html and php. Finally, I added web01-hazel to my Active Directory.

Since Active Directory is a Windows domain system, it doesn't natively work with Linux distributions. However, there are a series of libraries that have been developed to enable active directory services on Linux. 

### Linux Domain Join

Here are some of the available libraries for compatibility between Linux and Active Directory services:

```realmd ``` : allows the process of discovering and joining ADs


``` samba ``` : facilitates shared file services between Linux and Windows 


``` samba-common ``` : required dependencies for Samba libraries, such as configuration files and packages


``` oddjob ``` a background service that runs specific tasks with root privileges on behalf of regular users, without giving them root access


```oddjob-mkhomedir```: generates new home directories when domain users sign in for the first time


```sssd```: handles authentication and user/group lookups against AD. It can also cache credentials so previously logged-in domain users can still sign in if the domain controller is offline


```adcli```: enables the ability to alter AD configurations for the machine via bash


```samba-common-tools```: more utilities you can add to samba


```krb5-workstation```: used to authenticate users and computers. Also used for ticketing services.


```openldap-clients```: Allows you to query the AD on Linux 


```policycoreutils-python```: SELinux management tools that let the system adjust security policy

Here are some methods to install some of these libraries:

```bash 
# Debian
sudo apt install realmd samba samba-common oddjob oddjob-mkhomedir sssd
```

```bash 
# Red-hat
sudo dnf install realmd samba samba-common oddjob oddjob-mkhomedir sssd
```

```bash 
# Python
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

```

Here is an example of how to add your Rocky Linux server to an AD

```bash 
sudo realm join --user=your-domain-admin-username@YOURDOMAIN.LOCAL YOURDOMAIN.LOCAL # e.g: sudo realm join --user=hazel.likhite-adm@HAZEL.LOCAL hazel.local
# Note: You must have the domain address UPPERCASE or it will not resolve the domain
```

### Apache Installation on Linux in an Active Directory

Apache is an open-source web server used to handle HTTP and HTTPS requests from other devices.

To install Apache run the command listed below:

```bash 
# Debian
sudo apt install apache2 ufw
```

```bash 
# Red-hat
sudo dnf install httpd
```

```bash 
# Python
sudo yum install httpd

```

After installing Apache, you need to allow HTTP/80 and HTTPS/443 to pass through your firewall. You can do this by entering the commands below:


```bash 
# Red-hat
firewall-cmd --add-service=http --add-service=https --permanent && firewall-cmd --reload 
```

```bash 
# Debian
sudo ufw allow 'Apache Full' && sudo ufw enable
```
Then enable and start the httpd service using

```bash
# Debian
sudo systemctl restart apache2 && sudo systemctl enable apache2

# Red-Hat
systemctl enable httpd && systemctl start httpd
```
Verify the web server has started by navigating to the HTTP web server page on a web browser by using the IPv4 address or the hostname:

```http://192.168.X.X```

```http://hostname```  

```http://web01-hazel```

Once the web server is up and running, we can configure our first page. But before we get ahead of ourselves, we must disable the default page we were directed to. Navigate to the welcome configuration file and put a # in front of every line with the command:
```bash
sudo nano /etc/httpd/conf.d/welcome.conf
```  
Alternatively, you can delete the file by running 

```bash
sudo rm /etc/httpd/conf.d/welcome.conf #WARNING This will delete the file permanently!!
```
Now back to configuring our home page. We need to create a file called index.html in ```/var/www/html/```. To do that lets run

```bash
sudo nano /var/www/html/index.html # Include of your desired HTML code here!
```
To test if it worked navigate back to that same web-server URL from before and you will see your HTML file!

You can do the same process with PHP and an index.php file. Then you just navigate to the same URL + ```/index.php``` (e.g ```http://192.168.X.X/index.php``` or ```http://hostname/index.php```  or ```http://web01-hazel/index.php```)

```bash
# Installing PHP:

# Debian
sudo apt install php

# Red-Hat
sudo dnf install php

# Python
sudo yum install php

# Remember to restart httpd after installing php with

# Debian
sudo systemctl restart apache2

# Red-Hat
sudo systemctl restart httpd

```

[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Assignments]]

[[SYS-255-Notes]]


## 11/1/26 Lab 08 | Bash Scripting

In this lab, I made some simple bash scripts on web01-hazel that automate tasks related to nmap and nslookup. I went a little bit beyond the instructions and created a function to install nmap if it is not installed on the device before running a bash script that requires nmap. You can find the scripts I wrote for this lab in the [scripts](https://github.com/hlikhite/tech-journal/tree/main/scripts) folder.


[[SYS-255-Configuration]]

[[SYS-255-Terms]]

[[SYS-255-Assignments]]

[[SYS-255-Notes]]
 