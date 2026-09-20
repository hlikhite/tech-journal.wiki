This wiki section exists as a documentation of my assignments in SYS-255 at Champlain College.

## 9/19/26 Secure SSH 

In this assignment, I learned how to disable remote access to the root user on my DHCP server in order to secure SSH. I did this by removing ‘PermitRootLogin yes’ from the ```/etc/ssh/sshd_config.d/01-permitrootlogin.conf``` file to disable the ability to log into root over SSH. Then I restarted the ssh service with systemctl in order to implement my changes.

### Difference between ```/var/log/btmp``` and ```journalctl -u sshd```

The ```/var/log/btmp file``` is a dedicated record made up of invalid login attempts. It specifies the user, login type (ssh, local, etc.), IP address, and time. 

```Journalctl``` is a log of all systemd services. The ```-u``` parameter specifies a particular systemd service. ```sshd``` is the service specified by the parameter. 

While ```/var/log/btmp``` only records invalid logins, the ```journalctl``` command will list _all_ systemd log information related to the sshd (SSH) service, including valid attempts, activity, port numbers, ssh version, etc.



## 9/19/26 Linux Filesystem 

### Linux File Permissions

There are three permission groups to each file and directory: ```user```, ```group```, ```other```. These three permission groups can be granted a mix of ```read```, ```write```, or ```execute``` permissions.

In terms of directories, this determines if someone can read the contents of the directory, edit the contents of the directory, or access the contents of the directory.

In terms of files, this determines if someone can read the file, modify the file, or execute the file if it is an executable.



**Creating users and groups**

To create a user, you would run the command ```sudo useradd username```. To set the user’s password, you would run ```sudo passwd username```. For example, to create the user hazel I would run the following commands:
 
```bash
sudo useradd hazel # to create the hazel user
```
```bash
sudo passwd hazel # to set hazel’s password. 
```

Similarly, if I want to create a group I would use the command ```bash sudo groupadd groupname```. For example:

```bash
sudo groupadd accounting # to create a group called accounting
```

And to add a user to the group, I would use the command ```bash sudo usermod -aG groupname username```. For example:
```bash
sudo usermod -aG accounting hazel # to add hazel to the accounting group'
```


**Reading permissions in Linux**

Permissions are always read in the order ```user```/```group```/```other```, then the name of the user and group tied to the permission. 

 
```rwxrw-r-- hazel accounting``` # In this set of permissions, the user (hazel) owns the file/directory, and has read (r) , write (w), and execute (x) permissions. The group (accounting) has read (r) and write (w) permissions. Any other groups or users have read (r) permissions.

```rwxr----- hazel accounting``` # In this set of permissions, the user (hazel) owns the file/directory, and has read (r), write (w), and execute (x) permissions. Members of the marketing group have only read (r) permissions. Other users and groups have no permissions.

```rw------- hazel accounting``` # In this set of permissions, the user (hazel) owns the file/directory, and has read (r) and write (w) permissions. The accounting group, and every other group and user has no permissions to the file. 




**Permission management**

If you want to change the user group or group group of a file or directory, you can run the commands sudo chown username /path for the user or sudo chgrp group /path for the group. For example:



```bash
sudo chown hazel /accounting # sets the user group to hazel for the directory /accounting 
```


```bash
sudo chown hazel /accounting/numbers.txt # sets the user group to hazel for the file numbers.txt located in the accounting directory
```
```bash
sudo chown -R hazel /accounting # the addition of -R sets the user group to hazel for the directory and everything within the directory
```
```bash
sudo chgrp accounting /accounting # sets the group group to accounting for the /accounting directory
```
```bash
sudo chgrp accounting /accounting/numbers.txt # sets the file group to accounting for the file numbers.txt located in the accounting directory
```

To show the current permission groups and their permissions granted, similar to the example above, you can run the command ls -l to list the permissions of a file or ls -ld to list the permissions of a directory. 

To change the permissions to a file or directory, you can use the chmod command. 

The easiest way to use chmod is to use the letters that represent each permission group and rwx permissions using addition and subtraction.

Read = ```r```

Write = ```w```

Execute = ```x```

User = ```u```

Group = ```g```

Other = ```o```

You can add or remove permissions with the plus(```+```) and minus(```-```) symbols. For example, if I wanted to change the permissions from rwx to rw for the user group, I would use the command ```chmod u-x /path``` to remove the execute permission from the user group. If I wanted to add it back, I would use the command ```chmod u+x /path```. 

There is a shorter version of the chmod command that uses three numbers, each representing both a group and a level of permission in order (```user```/```group```/```other```). 

```r = 4```

```w = 2```

```x = 1```

For example, if I wanted to set the permissions to ```rwxrw-r--```, I could run the command ```chmod 764 /path```. This would set ```rwx```  (4+2+1=7) for the ```user``` group, (4+2=6) to set ```rw-``` for the ```group``` group, and ```r--``` (4=4) for the ```other``` group. If I wanted to change those permissions to ```rw---x---```, I would run ```chmod 610 /path```. This would set ```rw``` (4+2=6) for the ```user``` group, ```x``` (1=1) for the ```group``` group, and no permissions (0=0) for the ```other``` group. 
