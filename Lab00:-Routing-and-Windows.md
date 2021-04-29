# Initial steps
* Make sure Network adapter 1 is set to LAN-nicholas.martel with the exception of fw01 which should have Network adapter 2 set to LAN-nicholas.martel
## Firewall
* In this lab We first setup the firewall. The important bits are as follows:

`We are not using VLANs`

`VMX0/em0 and VMX1/em1 are WAN and LAN respectively`

`WAN interface should be set to your assigned IP mine was 10.0.172.8/24, while the LAN IP should be set to 10.0.5.2/24`

`WAN upstream gateway address is 10.0.17.8`

`not using IPv6 on WAN or LAN`

`not using the firewall for DHCP on the LAN`

`Do not revert to http`

* firewall config to 10.0.5.2 after you fully setup wks01

## Wks01

* Normal Windows setup, IP = 10.0.5.100 255.255.255.0, gateway and dns of 10.0.5.2, hostname set to wks01-nicholas (CHANGE DNS SETTING TO 10.0.5.5 ONCE AD IS SET UP)

* Go to 10.0.5.2 on your browser and follow the setup wizard and change only these things 

Hostname: `fw01-nicholas`

Domain: `nicholas.local`

Primary DNS Server `8.8.8.8`

Uncheck `block RFC1918 Private Networks`

## AD02 - Server Core

### Change admin password and once you are in set these settings using `sconfig`

IP: `10.0.5.5`

Netmask: `255.255.255.0`

Gateway: `10.0.5.2`

Host/Computer name: `ad02-nicholas`

Make sure updates are set to `manual windows update`

Preferred DNS `10.0.5.2` (make sure you change to 10.0.5.5 once you get all set up)

### After reboot, type the following commands in a command line window

`powershell`

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

`Install-ADDSForest -DomainName nicholas.local`

After all the install prompts, it should now say `nicholas\administrator` after executing a `whoami` in a command line window

## MGMT01

1. Configure like normal windows, Ip 10.0.5.10, dns = 10.0.5.5, hostname = mgmt01-nicholas, and join it to * * domain then reboot

1. log in as a domain user not local user

1. install the following features

`Remote Server Administration Tools`

`Role Admin Tools`

`ad ds and ad lds tools, dhcp and dns server tools and file service tools`

1. Add ad02 to list of managed servers

2. add the domain user and domain admin with nicholas

3. create reverse lookup zone for 10.0.5

4. create A and PTR records for fw01, ad01, wks01, mgmt01

## Terms of research

* PowerShell

* vSphere

* Virtualization

* pfSense