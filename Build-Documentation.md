# Build Documentation
Build Documentation for Group 4's SYS265 Final Project.
***

## Directory
* [Configuring Windows Core Through the Command Line & Domain Setup](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#configuring-windows-core-through-the-command-line)
* [Joining a Domain Through Powershell (On Windows Machines)](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#joining-a-domain-through-powershell-on-windows-machines)
* [Joining CentOS Machines to a Domain](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#joining-centos-machines-to-a-domain)

## Ubuntu:
* [Networking an Ubuntu Server](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#networking-an-ubuntu-server)
* [Changing Hostname on Ubuntu](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#changing-hostname-on-ubuntu)
* [Adding a Sudo User to Ubuntu](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#adding-a-sudo-user-to-ubuntu)

## Firewall
* [Firewall Setup](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#firewall-setup)

## DHCP
* [DHCP Setup](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation#dhcp-1)

***

## Configuring Windows Core Through the Command Line
1. Log on and enter a new password when prompted
2. `sconfig` and change the settings to the following:
> * IP: 10.0.5.5
> * Netmask: 255.255.255.0
> * Gateway: 10.0.5.2
> * Preferred DNS: 10.0.5.2
> * Computer name: ad01-jason
> * Manual Windows Update
3. Restart when prompted for computer name. You are now ready to create your domain.
4. Now, invoke powershell (`powershell`)
5. Install AD: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
6. Install the Forest with the command `Install-ADDSForest -DomainName domain-name.local` and enter password when prompted
7. After installation is complete, if you use the command `whoami`, it should return "domain-name/administrator"

***

## Joining a Domain Through Powershell (On Windows Machines)
1. Open up a command prompt with administrator privileges
2. Invoke powershell with `powershell`
3. `add-computer -domainname "jason" -restart` and type in the username and password of a Domain Administrator
4. Your workstation will restart after implementing the domain change and you should now be a part of the domain.

***

## Joining CentOS Machines to a Domain
1. `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd` Installing Pre-req packages.
2. `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local` It will ask you for the password of the domain admin account.
3. `realm list` To see if it joined correctly.
4. You can now logout and login to the system as a domain user. (user@domain.local)

***
## Ubuntu
### Networking an Ubuntu Server
1. Figure out the name of the interface that you want to configure. Use the command "ip link" to see the interfaces (mine was ens160)
2. Navigate to your /etc/netplan directory, and you'll see a file called "00-installer-config.yaml". **Sudo** vi into this file
3. Change the file to look like this:
>      network:
>        ethernets:
>          ens160: //This is the name of whatever the interface you have
>            dhcp: no
>            addresses:
>                    - 172.16.1.12/24
>            gateway4: 172.16.1.2
>            nameservers:
>                    search: [domain-name.local]
>                    addresses: [172.16.1.2]
>        version: 2
>        renderer: networkd
4. Save the file
5. Then `sudo netplan apply`. If you have any errors, the program will tell you where they are.
6. Check that your changes are active by typing `ip addr` and see if your ens160 has changed IP addresses. You should now be able to ping inside and outside the network.

### Changing Hostname on Ubuntu
1. To view the current hostname, type `hostnamectl`
2. To change, type `hostnamectl set-hostname newhostname`
3. Verify that the name changed by again using the `hostnamectl` command
4. You will also want to **sudo** vi into "/etc/hosts" and change the second host (presumably "ubuntu") to your new host name and save.
5. Also, **sudo** vi into "/etc/cloud/cloud.cfg" and search for "preserve_hostname" and set that to true.
> The cloud also automatically disables root SSH, which is a nice feature for us.
6. **Make sure to add PTR and AAA records to the AD.**

### Adding a Sudo User to Ubuntu
1. In root, use the command `sudo adduser user`
2. Fill in the necessary information
3. To make the user a sudo user, use the command `usermod -aG sudo user`


# Firewall Setup
FW are setup with the following configurations
## Networking
* DNS Hostname: fw-group4
* Domain: group4.local
* IP Address: 172.16.1.2
* WAN Address: 10.0.17.3

## Setup
**WAN Address Configuration**
1. Select 2 to set interface ip address
2. Select 1 to pick the WAN interface
3. Do not use DHCP to configure the WAN IPv4 Address
4. Enter your address of 10.0.17.13
5. You are using a 24 bit subnet mask
6. For the WAN, your upstream gateway is 172.16.1.2
7. Use the gateway as your IPv4 name server as well
8. We will not be using IPv6, respond no when asked about DHCP
9. Press <Enter> to bypass IPv6 config
10. When asked about HTTP for the GUI, respond no
  
**LAN Address Configuration**
1. Select 1
2. No DHCP
3. LAN IP Address is 172.16.1.2 (same for all students)
4. Using 24 bit subnet mask
5. No upstream LAN gateway (you are the gateway). Press ENTER
6. No DHCP
7. Press Enter
8. Press Enter to bypass IPv6
9. Do not enable LAN DHCP Server
10. Do not revert to HTTP

**Continue Setup on MGMT1**
* Navigate to 172.16.1.2 and login to PfSense. Continue setting up the firewall here, and when complete you will be able to ping outside of the network.

# DHCP
DHCP1 & DHCP2 are setup with the following configurations
## Networking
* DNS Hostname: dhcp1-group4, dhcp2-group4
* Domain: group4.local
* IP Address: 172.16.1.10, 11
* Default Gateway: 172.16.1.2
* DNS Server: 172.16.1.12
* Alternate DNS Server: 172.16.1.13
## Setup
Go to the [Build Documentation](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation) for specific setup strategies relating to joining a CentOS machine to the Domain.

### DHCP Setup
**Setting up DHCP on CentOS7**
1. Install DHCP with `sudo yum install -y dhcp`
2. `sudo -i` to elevate to root and then `vi /etc/dhcp/dhcpd.conf`
3. Add the following to the end of the file
> subnet 172.16.1.0 netmask 255.255.255.0 {  
>     option routers 172.16.1.2;  
>     option subnet-mask 255.255.255.0;  
>     option domain-name "group4.local";  
>     option domain-name-servers 172.16.1.12, 172.16.1.13;  
>     range 172.16.1.100 172.16.1.150;  
> }  
4. Save and quit the file
5. Start the service with `systemctl start dhcpd`. Enable it to start on boot with `systemctl enable dhcpd`
6. Allow the server to receive DHCP requests through the firewall with `firewall-cmd --add-service=dhcp --permanent`, then reload `firewall-cmd --reload`
7. Check that DHCP is allowed through the firewall with `firewall-cmd --list-all`