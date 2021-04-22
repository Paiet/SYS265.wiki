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