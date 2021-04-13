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