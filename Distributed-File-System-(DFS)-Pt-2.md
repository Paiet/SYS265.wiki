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