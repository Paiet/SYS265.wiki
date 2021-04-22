* Configure fault tolerance
  * Add additional namespace servers for a domain-based namespace
  * Use failover cluster for standalone namespace
* Clone a Distributed File System Replication (DFSR) database
  * Speed up the process of adding a new replication partner
  * DFS Replication databases exist on every volume that contains replicated folder content

`Export-DfsrClone -Volume c: -Path c:\DfsrExport`

`Get-WinEvent "dfs replication" -MaxEvents 4 | fl`

`Copy c:\DfsrExport and preseed files to target using robocopy`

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