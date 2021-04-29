# Summary
## Setting up OUs via Powershell
* Install the AD module
  * Import-Module ActiveDirectory
* Create a new AD module
  * New-ADOrganizationalUnit "SoftwareDeploy."
* Move the User
  * Move-ADObject -Identity (LDAP path of the object to be moved) -TargetPath (LDAP path of end location)
  * To find the LDAP path, you have to work backward from the root directory
    * DC = domain name component
    * OU = organizational Unit
    * CN = Object Name
* "CN=objectname,OU=someOU,DC=domainname,DC=local"
* You can use Get-ADUser to get the user's LDAP name
* You can use Get-ADComputer to get the computer's LDAP name
* Delete an OU
  * Remove Protect from accidental deletion
    * Set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $False
  * Remove the actual OU
    * Remove-ADOrganizationalUnit -Identity (LDAP name)
## Setting up auto-install of Putty with Group Policy
* Set up a share on mgmt01 and add the putty .msi install file
* Install the Group Policy Management feature on the mgmt01 machine.
* Open up the Group Policy Management tool.
* Traverse the tree to your SoftwareDeploy OU
* Add a new GPO and name it Deploy SW
* In the right-hand pane, right-click your Deploy SW GPO and select edit.
* Traverse the tree to find Software Installation
  * Computer Configuration > Software Settings > Software Installation
* Right-click and select New > Package...
* Locate your putty .msi install file on your mgmt01 file share.
