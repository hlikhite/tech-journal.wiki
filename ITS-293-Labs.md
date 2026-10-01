This wiki section exists as a documentation of education labs I completed during the onboarding process of my internship at the Leahy Center.
# Phase 1

## Lab 1 | Setting Up a Network

In this lab, I set up a small network in Packet Tracer. It has two VLANs to separate wireless and wired devices on the network. It has been around a year since the last time I used Packet Tracer so I was a bit rusty, but it all came back to me quickly. It was exciting to get to build my own network. I used packet tracer a lot during my associate's degree, but the labs were locked-down with very little freedom or creativity permitted. I decided to set it up the network with a switch and an access control point instead of a wireless router because I was more familiar with the CLI than the GUI in Packet Tracer.

<img width="671" height="468" alt="image" src="https://github.com/user-attachments/assets/0c253668-f472-4705-b024-d9afdd3a70a0" />

## Lab 2 | Setting Up Your Lab Environment 

In this lab, I configured my Windows Server, Windows Workstation, and Rocky Linux VMs in Proxmox. I configured hostnames, IP addresses, subnet masks, default gateways, and DNS servers on all of the devices. I installed AD DS on my Windows Server and set it up as the domain controller of the forest hlikhite.local. Then I created domain admin and user accounts for myself.

This was a really intuitive lab for me because I have been setting up the exact same devices for my network in [[SYS-255]]. The configuration was almost exactly the same so it took me no time at all to finish setting it up. I think the main difference is that I didn't get to setup all of my pfSense Firewall/Router in this lab, it was mostly pre-configured. 

# Phase 2

## Lab 3 | Powershell

In this lab, I learned how to make command alias and function scripts for Powershell. This was a really fun activity and I spent a lot more time on it than was probably intended. I haven't coded in over a year, and I forgot how much I enjoy it. I was given the opportunity to build any function I wanted. Back when I used to use Windows as a daily driver, I found checking hashes to be very time-consuming. I chose to build a script that would check the hash and integrity of the file in one command. It would pull the specified hash-type from a file and check if it the hash result the file was supposed.

It's probably not the most efficient script of all time, but it was my first time making a script for Powershell. My past experience coding is in Python, so learning the syntax was probably the most difficult part.

```powershell
function hashchk([string]$path, [string]$type, [string]$expected) {
    $output = (Get-FileHash $path -Algorithm $type | Select-Object -ExpandProperty Hash)
    Write-Output "Output: $output"
    Write-Output "Expected: $expected"
    if ($output -eq $expected) {
        $result = $true
    }
    else {
        $result = $false
    }
    Write-Output "Result: $result"
}
```

<img width="1139" height="189" alt="image" src="https://github.com/user-attachments/assets/dc7f4a03-597a-4aeb-8407-362c73ce7c99" />

## Lab 4 | Certificate Authority

In this lab, I set up Certificate Authority on my AD Windows Server by installing AD CS. I setup a webpage on my Rocky Linux machine by installing Apache. I used Certificate Authority to give it an SSL certificate to allow HTTPS. This was a new activity for me, so it took me a while to fully figure out but it went fairly smoothly and there isn't any troubleshooting worth noting. I would love to get some more hands-on experience in this area in the future as I am not very familiar with it. 


<img width="830" height="593" alt="filename" src="https://github.com/user-attachments/assets/61de2ee4-5fa7-4263-80c8-b803f75e9e23" />

## Lab 5 | DNS

In this lab, I set up DNS Lookup Zones on my AD DS server/domain controller. I added the static addresses for my Firewall/Router, Apache server, and Workstation as hosts in the Forward Lookup Zone, and created aligning PTR records in the Reverse Lookup Zone. This allows my domain control to resolve host name-address and address-name mappings on my internal network, which other devices can use if they set their DNS to the domain controller. This lab was not difficult because I had already implemented this before in [[SYS-255]].



