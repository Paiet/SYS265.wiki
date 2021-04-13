## FW01

Start and Setup FW01 (Pfsense firewall) #1 to WAN and #2 to LAN

## Steps for setting IP address on FW01:
1. On the start screen select option 2 (by pressing 2), pick the WAN first

2. Configure IPv4 via DHCP: type "no" and hit enter

3. Enter your IPv4 address by doing these steps:

4. Enter the subnet: type "/24" and hit enter

5. Enter the upstream gateway in our case 10.0.17.108

6. Don't configure IPv6 WAN with DHCP6: type "no" and hit enter

7. **Skip WAN IPv6 address by hitting enter**

8. Don't revert to HTTP: type "no" and hit enter
 
## When back on the start screen **pick option 2** again but this time **select 2 - to configure LAN**
1. Enter IPv4 address, subnet 
2. Then f**or LAN** hit **enter** and IPv6 hit **enter**
3. Don't enable DHCP server on LAN by typing "no" and hitting enter
4. Revert to HTTP webConfig: n
## WKS-01
**Make sure network adapter is set to the LAN**
1. Setup new local administrator: 
  2. Search lusrmgr.msc
  3. right click new-user set it up, change passsword to never expire.
  4. Add it to administrators
> Go to change adapter properties: 
      > Give the system static IP address, of 10.0.5.100, netmask 255.255.255.0, and gateway and DNS as 10.0.5.2
      > Also change the hostname, search rename in windows and rename it to what you want
 > Now navigate to 10.0.5.2 on google which is our default gateway also pfense
      > Following the FW01 wizard adjust accordingly:
           > hostname change to fw01-nicholas
           > domain: nicholas.local
           > Primary DNS Server: 8.8.8.8
           > Uncheck block RFC1918 Private Networks
           > Now your wks should be able to ping the LANs gateway 10.0.5.2, and resolve ping google.com
## AD01 Server Core:
> Network adapter to the LAN
> Sconfig it up!
    > Go into network settings:
        > IP: 10.0.5.5
        > Netmask: 255.255.255.0
        > Gateway: 10.0.5.2
        > Preferred DNS: 10.0.5.2
    > Then go into computer name and change it to ad01-nicholas
# Installing AD on Server Core:
 > On AD01-nicholas, on command line type 'start powershell' or 'powershell'
 > From there run Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
 > After that works, run: Install-ADDSForest -DomainName nicholas.local
 > To make sure it works in command prompt type whoami and your domain with account should appear
# Join WKS01 to the domain:
 > Go to IPv4 network adapter properties and change the DNS to automatic
 > In powershell run Add-Computer -DomainName "nicholas.local" -restart
 > Prompted with credentials type nicholas\administrator, with the password.
## Configure MGMT01
***
