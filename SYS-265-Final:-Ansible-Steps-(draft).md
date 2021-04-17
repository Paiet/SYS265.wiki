# First Setup and Network MGMT02 (ubuntu box)
* After logging in using Champ users' creds. 
* Elevate to root using: sudo -i and type Champuser's password
* As root cd to /etc/netplan
  * cd /etc/netplan
* Edit the .yaml file ussing 
  * vim
*Make sure to make a backup of the default 50-cloud-init.yaml
* Apply the netplan settings
  * sudo netplan generate
  * sudo netplan apply
* Set the hostname
  * sudo hostname mgmt2
* Update the packages
  * sudo apt-get update
# Preparing for SSH Capabilities
* Install putty on mgmt1
* Enable and run sshd
  * systemctl enable sshd
  * systemctl start sshd
* Open firewall ports for sshd
  * sudo ufw allow ssh
# Domain Join
* Pull down this script and run it
  * wget https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/autojoinub.sh
  * wget -O autojoin.sh tiny.cc/dug11
  * The tiny.cc link may have changed.
  * The script accepts two flags -d and -u
    * -d specifies the domain
    * -u specifies the domain admin user
 * What this script does:
  * Installs samba, samba-common, realmd, oddjob, oddjob-mkdhomedir, sssd, sssd-tools, libnss-sss, libpam-sss, adcli, packagekit
* Uses the realm join command to join a domain
# Setting up PFsense for Ansible
* Using the web interface to configure the firewall, go to System > Advanced
  * Enable SSH and select use public key
* Add a deployer user
  * Go to System > User Manager > Add User
  * Make sure the admins group is in the member of box.
  * Copy the raw text in the id_rsa.pub file and paste it in the authorized SSH keys box.
    * cat .ssh/id_rsa.pub
* Check the functionality by trying to ssh from the deployer account on the ansible controller.
 # Installing Ansible
* Create a local user named deployer with sudo privileges
* Log in as them and do all your ansible work with this account
* Install the Ansible install script
  * wget https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/ansible/ansible.sh
  * wget -O tiny.cc/ansib
* Run this script as a domain administrator
  * This script comes with certain options
    * -i Installs Ansible repositories and creates a key. Run this first on the Ansible controller
      * Make sure you do NOT specify a password for the ssh key
    * -s <hostname> SSHs in to the targeted box and sends over the authorized ssh key. It sets the default password for deployer to password.
* Use the -s flag to add each of your linux boxes.
# Installing ansible-pfsense/pfsensible.core
* Install ansible-pfsense
  * ansible-galaxy collection install pfsensible.core
* Create a inventory.txt
* Use this format
[group_name]
  hostname
  1.2.3.4
* Create multiple sections for your util host, firewall, dhcp boxes, and any other
* Test this by pinging
* ansible -i <path to inventory.txt> -m ping all
# Setting up Ansible to deploy nginx
* Install the nginx role
  * ansible-galaxy install geerlingguy.nginx -p roles/
* Download the playbook
  * wget https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/ansible/nginx.yaml
  * wget -O nginx.yaml tiny.cc/nxg11
  * If your host is not named util, change the hosts line to reflect the correct hostname
  * This playbook installs nginx on the util host
* Run the playbook
  * This assumes you are in the ansible directory
  * ansible-playbook -i roles/inventory.txt roles/nginx.yaml
  * If not, make sure -i points to your inventory file, and the other file is your playbook
* Check to see if the util box is running a webserver.
# Setting up DC1 and DC2 to be controlled by Ansible
* Create a group called DC to your ansible inventory.txt
* Add this to the end of the line. These variables store login credentials and other important things
`ansible_user=<username> ansible_password=<password> ansible_connection=winrm ansible_port=5986 ansible_winrm_server_cert_validation=ignore`
* Download this script onto your domain controllers and run it
  * Invoke-WebRequest -OutFile ansible.ps1 https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1
* Open Powershell on your Domain Controllers and unblock the script and run it
  * Unblock-File ansible.ps1
  * .\ansible.ps1
* Check the connection with this command on your ansible controller
  * ansible -m win_ping -i roles/inventory.txt dc
  * We use win_ping because it is designed to work with Windows.
# Troubleshooting
* msg: failed to connect to the host via ssh: ssh: connect to host port 22: Connection timed out
  * Fix: Add the group variables to your inventory.txt
* module_stderr: Exception calling Create with 1 argument . . .
  * Use win_ping instead of ping
# Running the big playbook
* Download the playbook here
  * wget https://raw.githubusercontent.com/SirSertile/Group1.2-FinalProject-SYS265/master/ansible/linux.yaml
  * wget -O linux.yaml tiny.cc/lng11
* Run the playbook on all the hosts
  * ansible-playbook -i inventory.txt roles/linux.yaml
  * Run it with the -C option first to dry-run it and tweak settings as desired.
* What does this playbook do?
  * Split into 3 main sections
    * Installing apt package
      * This targets the ubuntu boxes
      * Runs the command apt-get install -y ranger
      * Ranger is a file browser that works in a terminal and uses vim-like commands.
      * This uses the become: true option to escalate to sudo
    * Installing yum package
      * This targets the centos boxes
      * Runs the command yum install -y git
      * This uses the become: true option to escalate to sudo
      * Creating a linux user
      * This targets the centos boxes
      * This uses the become: true option to escalate to sudo
      * Runs the command adduser Devin to create a user
      * Runs the command echo "DEVINpass" | passwd Devin -e -w 30 -x 60
        * This uses shell: instead of command: as shell: allows interpretation of pipes and other shell commands
        * This sets the default password to DEVINpass
        * Requires a new password at 60 days and warns about this at 30 days.
        * -e means that when Devin first logs in, he will be prompted about creating a new password.
* Creating a Windows user
  * This targets the domain controllers group
  * This uses the win_domain_user module to create a domain user