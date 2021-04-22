## Setup

First, we set up the Centos 8 box with nmtui, which we’ve used before. We set up the system initially with the configs:

* IP: 10.0.5.123/24
* Gateway: 10.0.5.2
* DNS: 10.0.5.5
* Domain: michael.local
   * Hostname Test-michael We then disabled SSH remote root login via the config file located at /etc/ssh/sshd_config and then changing the PermitRootLogin line from yes to no

## nmcli

This is a command-line tool used to perform the same function as nmtui. We used the command nmcli con mod ens192 ipv4. Addresses 10.0.5.234 to change our IP to 10.0.5.234. We then used the command systemctl restart NetworkManager to restart the connection to work, and then nmcli con up ens192 to ensure the connection was working.

## Cockpit

This is a service that allows for remote management via a web console. First, we opened up the port on our firewall in the Centos 8 box for this service. Firewall-cmd --permanent --zone=public --add-port=9090/tcp then we went and enabled the service as well via the command **firewall-cmd --permanent --zone=public --add-service=cockpit This feature allows for the standard terminal as well as graphical options for other features such as joining a domain. This is done via clicking on the system and then adding to the domain with a domain user login. We then added the domain admin group by using visudo and then typing in the line %domain\ admins@michael.local ALL=(ALL) ALL

## Adding another machine

Next, we added WEB01 to the service by repeating the process after installing cockpit via yum install cockpit Then we went into the cockpit GUI added the machines by going to the bottom of the dashboard and then adding the machine via IP and log in.
