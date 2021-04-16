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