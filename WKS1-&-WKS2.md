WKS1 and WKS2 are setup with the following configurations
## Networking
* DNS Hostname: wks1-group4, wks2-group4
* Domain: group4.local
* IP Address: Dynamic
* Default Gateway: 172.16.1.2
* DNS Server: 172.16.1.12
* Alternate DNS Server: 172.16.1.13
## Setup
Go to the [Build Documentation](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation) for specific setup strategies relating to joining a windows system to a domain.

**Change IP to be given by DHCP server**
1. Go into adapter settings in network.
2. Right click on Ethernet0 and select properties
3. Click on Internet Protocol Version 4 and select properties
4. Select "Obtain an IP Address automatically" and "Obtain DNS Server address automatically".
5. Click OK
6. Click close
7. DHCP should now work. If necessary, in cmd, `ipconfig /release` then `ipconfig /renew` to gain a new IP Address.