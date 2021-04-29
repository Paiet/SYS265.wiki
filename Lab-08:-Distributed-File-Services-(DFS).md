## Prerequisites
There are two new Server Core 2019 VMs in your environment. They need to be properly networked, joined to your domain, and viewable via MGMT01. 
You may pick your own open LAN based IP addresses for these systems.

* On DFS1 and DFS2 click edit and change Network Adapter 1 from WAN to LAN
* Open DFS1 box
* change password
1. type sconfig
2. type 1
3.   type d (for domain)
4.     Domain Name: nicholas.local
5.     Specify an authorized domain/user: nicholas.martel-adm
6.     Click No
7.     Click Yes
8. type 2
9.     Computer Name: dfS1-yourname
10. type 8
11. type 1
12.   type 1
13.     type s (for static)
14.     IP:  10.0.5.16
15.     Subnet mask: 255.255.255.0
16.     Gateway: 10.0.5.2
17.   type 2
18.     Preferred DNS: 10.0.5.5

Open DFS2 box
1. change password
2. type sconfig
3. type 1
4.   type d (for domain)
5.     Domain Name: nicholas.local
6.     Specify an authorized domain/user: nicholas.martel-adm
7.     Click No
8.     Click Yes
9. type 2
10.     Computer Name: dfS2-yourname
11. type 8
12. type 1
13.   type 1
14.     type s (for static)
15.     IP:  10.0.5.17
16.     Subnet mask: 255.255.255.0
17.     Gateway: 10.0.5.2
18.   type 2
19.     Preferred DNS: 10.0.5.5
## Setting up the Shares
### Setting up network architecture on File System Nodes
* Network and domain join all your File System Nodes
* Run /Windows/System32/en-US/powershell.exe
  * You may need to cd to /Windows/System32/en-US/ and then run powershell.exe
### Setting up management server
* Install all the File Services Tools on your management Server. This is located under the Features tab in the Add Roles and Features Wizard.
* Go into Manage > Add Servers and add all the file system nodes
### Setting up shares on each file server
* Open up computer management
* Go to Shared Folders > Shares
* Right-click to create a New Share
* Create it with the desired settings.
* Set the sharing permissions to give admins full access, but everyone read-only access
* Create a folder named after each machine (i.e., dfs1 on dfs1-nicholas)
## Setting up the Distributed File System
### Setting up the roles and features on the management server
* Add the DFS Management Tools Feature
* Add the DFS Replication and DFS Namespace Server Roles
### Setting up the roles on the file system nodes
* Add the DFS Replication Server role
### Create a DFS namespace on the Management Server
* Right-click on the management server and select DFS Management
* Select Add Namespace
* Select your management server by name
* Name the new namespace dfsshare
  * On this step, choose the edit settings option
  * Select All users have Read and Write Permissions
* Wait for your namespace to be created.
* Create a folder in the namespace by right-clicking on your share and selecting a new folder
* Name the folder SYS265
* Add targets pointing to the folders you created on your file system nodes
* Select yes when prompted if you want to create a replication group to synchronize the folders
* Make sure all of your file system nodes are listed in the Replication Eligibility tab
* Select the Full Mesh topology
* It takes a while for the rules to propagate. Go get yourself a drink of your preferred beverage while you wait.

# MORE!!!
* Common branch office issues
  * Physical security
  * Lack of local IT
  * Low bandwidth
  * Corp office resources
  * Small number of users
* Install and configure DFS namespaces
  * Part of File Services server role
  * Install using Server Manager or PowerShell
`Install-WindowsFeature FS-DFS-Namespace -IncludeManagementTools`

* More:
 * Configuration options
    * Domain-based
    * Stored in Active Directory
 * Replicate to other DCs for high availability
    * Standalone
    * Option when AD DS is not available
* Windows Server failover cluster for high availability

## Distributed File System (DFS) Pt 2
* Configure DFS replication targets
  * Keep the contents of folder targets in sync
  * Install DFS Replication on replication group members
  * Add additional folder targets
  * Create replication group
* Configure replication scheduling
  * Configured during creation of replication group
  * After creation, right-click replication group -> Edit Replication Schedule
* Configure Remote Differential Compression (RDC) settings
  * Replicates changes blocks instead of entire file
  * By default, only files larger than 64KB or larger
  * Disable on properties of replication connection
* Configure staging
  * New or modified files are compressed and cached in staging folder
  * Receiving server stores in staging folder, uncompresses, and moves to folder
  * Properties of member server in replication group
  * Modify path and quota
## Distributed File System (DFS) Pt 3
* Configure fault tolerance
  * Add additional namespace servers for domain-based namespace
  * Use failover cluster for standalone namespace
* Clone a Distributed File System Replication (DFSR) database
  * Speed up process of adding new replication partner
  * DFS Replication databases exist on every volume that contains replicated folder content

`Export-DfsrClone -Volume c: -Path c:\DfsrExport`

`Get-WinEvent "dfs replication" -MaxEvents 4 | fl`

`Copy c:\DfsrExport and preseed files to target using robocopy (See hints)`

`Import-DfsrClone -Volume c: -Path c:\DfsrExport`

* Recover DFSR databases
  * Preserved file types
     * Conflicted
     * Deleted
     * Preexisting
* Moved to <replicated folder>\DfsrPrivate\ConflictsAndDeleted or <replicated folder>\DfsrPrivate\Preexisting
* Records files in xml manifest
     * ConflictAndDeletedManifest.xml
     * PreexistingManifest.xml

`Get-DfsrPreservedFiles -path c:\sales\DfsrPrivate\ConflictAndDeletedManifest.xml`

`Restore-DfsrPreservedFiles -[RestoreToOrigin | RestoreToPath]`

* Optimize DFS Replication
  * Add RAM
  * Increase staging quota
  * Multiple hubs