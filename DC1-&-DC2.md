DC1 and DC2 are setup with the following configurations
## Networking
* DNS Hostname: dc1-group4, dc2-group4
* Domain: group4.local
* IP Address: 172.16.1.12,13
* Default Gateway: 172.16.1.2
* DNS Server: 127.0.0.1 (Itself)
* Alternate DNS Server: 172.16.1.12,13 (The opposite system)
## Setup
Go to the [Build Documentation](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation) for specific setup strategies relating to domain creation.

## Redundant Setup on DC2
* Join DC2 to domain
* Add it to mgmt1
* Give DC2 the DNS role
* On DC2 DNS, Add Secondary Zone from DC1 "group4.local"
> We used [this link](https://www.readandexecute.com/how-to/server-2016/dns/configure-secondary-zone-windows-server-2016/) to help us set this up.