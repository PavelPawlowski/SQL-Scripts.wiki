# Partitioning
 
Contains stored procedure for managing partitioned tables.

## [sp_tblCleanupRetentionWindow](sp_tblCleanupRetentionWindow)
Drops all partitions prior a retention window
## [sp_tblCreatePartitionFunction](sp_tblCreatePartitionFunction)

Generates Partition function for specified ranges in specified format.

## [sp_HelpPartitionFunction](sp_HelpPartitionFunction)

Provides information about the partition function including partitions it will generate and their boundary values.
Procedure also lists depended partition schemes and tables/indexed views/indexes using that partition function.

## [sp_HelpPartitionScheme](sp_HelpPartitionScheme)

Provides information about the partition scheme including the partition function it is based on and partition boundary values.
Procedure also lists depended tables and indexes using the partition scheme.