## Setup

This lab was all about automation, specifically software installation and command execution. We used this on Ubuntu 18.04, CentOS 7, and Windows Server 2019. We used three new VMs in this lab

* controller: 10.0.5.90 Ubuntu
* ansible1: 10.0.5.91 CentOS
* ansible2: 10.0.5.92 CentOS

And then, we used mgmt01 for the Windows VM

After getting them connectivity, we added PTR and A records for our three new VMs

We then changed the password of the user "deployer" to one we knew on the controller. If there was no such user, we created them and made sure they were a sudo user

## Ansible Installation on the controller

The following are a series of commands to be issued into the command line on the controller to install ansible:

`$sudo apt-add-repository ppa:ansible/ansible`

`$sudo apt-get update`

`$sudo apt-get install sshpass ansible -y`

`$sudo apt-get install python3-pip python-setuptools -y`

`$sudo pip install wheel pywinrm pywinrm[kerberos]`

Ok, now with all that successful we will move to move to ansible1 and 2 to get our sudo user set up

## Setting up deployer and passwordless SSH

We will be setting up deployer a bit differently on **ansible1 and ansible2**, and we will be editing a new file we create in `/etc/sudoers.d/` called `sys265`. Once created, we will add this line, `deployer ALL=(ALL) NOPASSWD: ALL`, which will allow the user deployer to elevate to root without a password

Next, we will create an RSA key pair on the **controller** with `ssh-keygen -t rsa -C "sys265"`

Then, we will add public keys to ansible1 and ansible2 with `ssh-copy-id -i ./id_rsa.pub deployer@ansible1-nicholas and ssh-copy-id -i ./id_rsa.pub deployer@ansible2-nicholas`, respectively.

Then I used a command to allow the passwordless SSH for 4 hours at a time, `ssh-add -t 14400`

To test your new access, use `ssh deployer@[hostname]` and login

## Using Ansible

First, we must set up a directory for ansible, `mkdir -p ansible/roles`, then cd to ansible and create a new file called inventory.txt, vi inventory.txt, add ansible1-nicholas and ansible2-nicholas on separate lines and save the file. (esc --> :wq)

To test the functionality of ansible

`$ansible all -m ping -i inventory.txt`

`$ansible all -a pwd -i inventory.txt`

`$ansible all -a hostname -i inventory.txt`

**To add a role to an ansible system: In inventory.txt**, above the desired system, add the role you want in brackets; for example, for webmin, it would be

`[webmin]`
`ansible2-nicholas`

Now to take we would use Ansible Galaxy to download scripts. To do that, `ansible-galaxy install semuadmin.webmin -p roles/` where semuadmin is the author of the script, and webmin is the role

## Playbooks

While in the roles directory, create a file called webmin.yml <-- my file

To execute your new playbook from the ansible directory `ansible-playbook -i inventory.txt roles/webmin.yml`

Now you can go to https://ansible2-nicholas.nicholas.local:10000

To ensure that ansible1 was not left lonely, we also added a role there, and I chose a role called DataDog, which can be found here https://galaxy.ansible.com/datadog/datadog.

We followed the same steps that we did for webmin, which is

* ansible-galaxy install datadog.datadog -p roles/

* create datadog.yml

* run the playbook ansible-playbook -i inventory.txt roles/datadog.yml

* access the server IP address with web browser

## Automating Windows

The first step here is to test whether or not windows is even capable of using ansible!

On **mgmt01-nicholas** I installed a script with this command:

`wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1`

Then I changed to admin PowerShell and ran the script:

`Unblock-File .\ansible.ps1`

`.\ansible.ps1 -Verbose`

Traveling back to the land of Linux, we went to the **controller** and added new lines to inventory.txt, mainly a new group called [windows] and a tag to go with it [windows:vars]

After successful windows ansible testing, our next task was to use win_chocolatey to do remote deployment of software on mgmt01, and we did this by adding yet another file in the roles folder, this time called windows_software.yml and adding our instructions, which included firefox and 7zip installs. My example is down below with the next paragraph.

Next, we deployed the playbook `ansible-playbook -i inventory.txt roles/windows_software.yml --ask-pass`, which successfully installed 7zip and firefox. You can just as easily remove them by changing the state variable to absent rather than the present. The final task was the installation of notepad++ in the same way as firefox and 7zip. This is what my file looks like

Finish the lab by running `C:\Programdata\chocolatey\bin\choco.exe list --local-only` to see the list of installed programs through ansible