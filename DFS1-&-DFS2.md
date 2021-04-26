DFS1 & DFS2 are setup with the following configurations
## Networking
* DNS Hostname: dfs1-group4, dfs2-group4
* Domain: group4.local
* IP Address: 172.16.1.80,81
* Default Gateway: 172.16.1.2
* DNS Server: 172.16.1.12
* Alternate DNS Server: 172.16.1.13
## Setup
Go to the [Build Documentation](https://github.com/CyPH3RSkULL5/SysAdminFinalProject/wiki/Build-Documentation) for specific setup strategies relating to joining a Windows Server Core to the domain.
### DFS Setup
1. Install File Server Role on DFS1 and DFS2
2. On Computer Management on DFS1, create a new share called dfs1 with a path of "C:\dfs1" which allows Admins full access and all others read only. Do the same for DFS2, but with "dfs2" instead of "dfs1"
3. Shares should now be accessible across the network through: "\\dfs1-group4.group4.local\dfs1" and "\\dfs2-group4.group4.local\dfs2".