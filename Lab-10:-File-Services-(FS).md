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
* Moved to <replicated folder>\DfsrPrivate\ConflictsAndDeleted or
  <replicated folder>\DfsrPrivate\Preexisting
* Records files in xml manifest
     * ConflictAndDeletedManifest.xml
     * PreexistingManifest.xml

`Get-DfsrPreservedFiles -path c:\sales\DfsrPrivate\ConflictAndDeletedManifest.xml`

`Restore-DfsrPreservedFiles -[RestoreToOrigin | RestoreToPath]`

* Optimize DFS Replication
  * Add RAM
  * Increase staging quota
  * Multiple hubs