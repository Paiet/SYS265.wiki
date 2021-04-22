Docker is a containerization program. It runs software on top of the host os instead of a hypervisor and another os.\
Some commands to know:

* `docker ps` - shows running containers

* `docker-compose up` - starts the docker yaml file in the current directory. If -d is added it is run as a daemon

* `docker-compose down -v` - turns off docker containers and destroys volumes attached to them

* `docker exec -it` (container name) /bin/bash - starts a bash session on the container. Essentially drops you to terminal in it.

Settings: Change WAN to LAN

How to configure IP address in ubuntu
      
      `cd /etc/netplan`

      `ls`

      `sudo  01-netcfg.yaml`

       network:
        version: 2
        renderer: networkd
        ethernets:
          ens160:
            dhcp4: false
            addresses: [10.0.5.12/24]
            gateway4: 10.0.5.2
            nameservers:
                addresses: [10.0.5.5]
      
(use space, not tab, exit and save)
      
Once done save and close the file and apply the changes with:

$sudo netplan apply

Verify the changes by typing:
     `$ip addr`
      https://linuxize.com/post/how-to-configure-static-ip-address-on-ubuntu-18-04/ 

How to change hostname
      `$sudo hostnamectl set-hostname docker01-nicholas`

      `$sudo emacs /etc/hosts`

        change line 2 from ubuntu to docker01-nicholas  
      
Edit the cloud.cfg file. #

To check if the package is installed run the following ls command :
      
      `$ls -l /etc/cloud/cloud.cfg`
      `$sudo vim /etc/cloud/cloud.cfg`
        
      Search for preserve_hostname and change the value from false to true, Save the file and close your editor.
      
      To Verify the change #

      `$hostname`

      0n mgmt add A and PTR records
      https://linuxize.com/post/how-to-change-hostname-on-ubuntu-18-04/

How to add a privilaged user and add group
      $id
      $sudo adduser sarah
      Add User to Sudo Group
      $sudo usermod -aG sudo sarah

How to disable ssh
      $cd /etc/ssh
      $ls
      $sudo emacs sshd_config
      scroll to PermitRootLogin, type no at end
      $sudo systemctl restart sshd
      $sudo systemctl status sshd
      https://phoenixnap.com/kb/how-to-create-sudo-user-on-ubuntu 

Deliverable 1 - follow instructions in screenshot
      use powershell to ssh from mgmt to docker, sudo -i, ping champlain

Install Docker:
      Follow steps 1-3 of link
      For step two replace ${USER} with sarah
      For step two skip last command (sudo usermod -aG docker username)
      https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Deliverable 2 - follow instructions in screenshot
      $systemctl status docker

Deliverable 3 - follow instructions in screenshot
      $docker version

Deliverable 4
      Follow step 4 of link or follow instructions of screenshot
      https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Deliverable 5
      Complete step 1 of link
      https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 

Deliverable 6 - follow instructions in screenshot

      `$docker run --rm archlinux:latest /bin/echo "HELLO SYS265"`

Deliverable 7 - follow instructions in screenshot
      `$cat /etc/lsb-release`
      
`$echo "Current Kernel is:$(uname -a)"`
      `$docker run -it archlinux /bin/uname -a`

Deliverable 8 -
      `$docker run --help`
      `$sudo ufw enable`
      `$sudo ufw allow 32768/tcp`
      
      `$sudo lsof -i:32768`
      `$netstat -tulpn`
      `$sudo ufw disable`
      `$sudo ufw reload`
      `$sudo ufw disable`
      `$sudo ufw enable`
      `$netstat -tulpn`
      
      `used wrong port, correct code is...`
      `$sudo ufw allow 49153/tcp`
      `$sudo ufw reload`
      
      https://www.ibm.com/support/knowledgecenter/STXKQY_5.0.5/com.ibm.spectrum.scale.v5r05.doc/bl1adv_firewallportopenexamples.htm 

Dockerized Wordpress -Follow steps in links
      `$mkdir ~/my_wordpress
      `$cd my_wordpress
      `$emacs docker-compose.yml
      enter text from box
      `$sudo systemctl restart docker`
      `$sudo systemctl status docker`
      `$ docker-compose up -d`
      
go to internet and enter
https://docs.docker.com/compose/wordpress/
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04