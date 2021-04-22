
## SNMP on pfSense

* Go to wks01, firewall gui on browser

* Find SNMP under services in drop down menu

Enable the `SNMP Daemon` and its controls

Location: `Lakeside`

Contact: Nicholas Martel

Community String: SYS265

Bind Interfaces: LAN

Restart SNMP ♻️

## nmon01

1. IP: `10.0.5.11`

2. Standard Gateway and DNS settings for my network

3. Hostname: `nmon01-nicholas`

4. add nmon01 to DNS

5. Create sudo user, disable root SSH

6. SSH via PuTTY from now on unless needed otherwise

7. `sudo yum install net-snmp-utils`