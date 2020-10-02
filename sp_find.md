# sp_find

Searches databases and server objects for specified string

## Usage

```SQL
sp_find parameters
```

## Parameters

Parameter | Data Type | Def. Value | Description
--- | --- | --- | ---
`@searchString` | `nvarchar(max)` | `NULL` | String to search for. Supports wildcars within the string. To search for substring include wildcards like `'%searchString%'`
[`@objectTypes`](#objecttypes)| `nvarchar(max)` | `N'DATABASE'` | Comma separated list of Object Types to search
`@databaseName` | `nvarchar(max)` | `NULL` |  Comma separated list of databases to search. NULL means current database.<br>Supports [wildcards](#wildcards).
`@searchInDefinition` | `bit` | `1` | Specifies whether to search in object definitions. If disabled, then only object names are being searched
`@caseSensitive` | `bit` | `0` | Specifies whether a Case Sensitive search should be done
`@outputTableName` | `nvarchar(128) | `NULL` | Name of output table to which the find results should be inserted
`@outputResults` | `bit` | `NULL` | Specifies whether results should be returned to caller.<br><br>Default `NULL` means search results are returned to caller if the `@outputTableName` is not provided. In case `@outputTableName` is provided then results are inserted into output table, but not returned to caller. This can be overriden by passing `1`.

To search through system objects, the system object types has to be explicitly specified in the `@objectTypes` parameter

## `@objectTypes`

Allowed Object Type              | [Scope](#search-scopes)        | Desccription                                              | Definition search scope
---                              | ----         | ---                                                       | ---
`DATABASE                           ` | N + D | Any database scoped object                                    | Depends on concrete object type
`SERVER                             ` | N + D | Any Server Scoped object                                      | Depends on concrete object type
`SSIS                               ` | N + D | Any SSIS related object (SSISDB or legacy in msdb)            | Depends on concrete object type
`AGGREGATE_FUNCTION                 ` | N + D | Aggregate funciton (CLR)                                      | assembly_class & assembly_method names
`APPLICATION_ROLE                   ` | N     | Application role                                              | 
`ASSEMBLY                           ` | N     | Assembly                                                      | assembly_class, assembly_method_names, assembly file_names
`ASYMMETRIC_KEY                     ` | N     | Asymmetric key                                                | 
`ASYMMETRIC_KEY_MAPPED_LOGIN        ` | N     | Asymmetric key mapped login                                   | 
`ASYMMETRIC_KEY_MAPPED_USER         ` | N     | Asymmetric key mapped user                                    | 
`CERTIFICATE                        ` | N     | Certificate                                                   | 
`CERTIFICATE_MAPPED_LOGIN           ` | N     | Certificate mapped login                                      | 
`CERTIFICATE_MAPPED_USER            ` | N     | Certificate mapped user                                       | 
`CHECK_CONSTRAINT                   ` | N + D | CHECK constraint                                              | T-SQL definition of the constraint
`CLR_DATABASE_TRIGGER               ` | N + D | Assembly (CLR) DML or DDL database Trigger                    | assembly_class & assembly_method names
`CLR_FUNCTION                       ` | N + D | Any CLR function (scalar, table-valued                        | assembly_class & assembly_method names
`CLR_SCALAR_FUNCTION                ` | N + D | Scalar function (CLR)                                         | assembly_class & assembly_method names
`CLR_SERVER_TRIGGER                 ` | N + D | Assembly (CLR) DML or DDL server Trigger                      | assembly_class & assembly_method names
`CLR_STORED_PROCEDURE               ` | N + D | Stored Procedure (CLR)                                        | assembly_class & assembly_method names
`CLR_TABLE_VALUED_FUNCTION          ` | N + D | Table Valued Function (CLR)                                   | assembly_class & assembly_method names
`CLR_TRIGGER                        ` | N + D | Assembly (CLR) DML or DDL (database or server) Trigger        | assembly_class & assembly_method names
`COLUMN                             ` | N + D | Column                                                        | T-SQL definition of computed columns
`CREDENTIAL                         ` | N     | Credential                                                    | 
`DATABASE_PRINCIPAL                 ` | N     | Any datbabase principal                                       | 
`DATABASE_ROLE                      ` | N     | Database role                                                 | 
`DATABASE_TRIGGER                   ` | N + D | Any (CLR, SQL) DDL (database) Trigger                         | depends on concrete object type
`DEFAULT_CONSTRAINT                 ` | N + D | DEFAULT constraint                                            | T-SQL definition of the constraint
`EXTENDED_STORED_PROCEDURE          ` | N     | Extended stored procedure                                     | 
`EXTERNAL_GROUP                     ` | N     | External group from Azure Active Directory group or application | 
`EXTERNAL_USER                      ` | N     | External user from Azure Active Directory                     | 
`FOREIGN_KEY_CONSTRAINT             ` | N     | FOREIGN KEY constraint                                        | 
`FULLTEXT_CATALOG                   ` | N     | Fulltext catalog                                              | 
`FUNCTION                           ` | N + D | Any fucntion (SQL or CLR                                      | Depends on concrete function type
`INDEX                              ` | N + D | Any index type                                                | index column names
`INDEX_CLUSTERED                    ` | N + D | CLUSTERED index                                               | index column names
`INDEX_CLUSTERED COLUMNSTORE        ` | N + D | CLUSTERED COLUMNSTORE index                                   | index column names
`INDEX_NONCLUSTERED                 ` | N + D | NONCLUSTERED index                                            | index column names
`INDEX_NONCLUSTERED COLUMNSTORE     ` | N + D | NONCLUSTERED COLUMNSTORE index                                | index column names
`INDEX_NONCLUSTERED HASH            ` | N + D | HASH Index (SQL Server 2014 and above)                        | index column names
`INDEX_SPATIAL                      ` | N + D | SPATIAL index                                                 | index column names
`INDEX_XML                          ` | N + D | XML index                                                     | index column names
`INTERNAL_TABLE                     ` | N     | Internal Table (EXPLICIT)                                     | 
`LINKED_SERVER                      ` | N + D | LinkedServer                                                  | Provider string
`OBJECT                             ` | N + D | Any schema scoped database object                             | Depends on concrete object type
`PARTITION_FUNCTION                 ` | N + D | partition function                                            | Partition range values
`PARTITION_SCHEME                   ` | N     | Partition scheme                                              | 
`PLAN_GUIDE                         ` | N     | Plan Guide                                                    | 
`PRIMARY_KEY_CONSTRAINT             ` | N     | PRIMARY KEY constraint                                        | 
`PROCEDURE                          ` | N + D | Any stored procedure (SQL, CLR or Extended)                   | Depends on concrete procedure type
`REMOTE_SERVICE_BINDING             ` | N     | Remote service binding                                        | 
`REPLICATION_FILTER_PROCEDURE       ` | N + D | Replication filter procedure                                  | Whole T-SQL Definition
`ROUTE                              ` | N     | Route                                                         | 
`RULE                               ` | N     | Rule                                                          | 
`SCHEMA                             ` | N     | Schema                                                        | 
`SEQUENCE_OBJECT                    ` | N     | Sequence Object (SQL Server 212 and above                     | 
`SERVER_PRINCIPAL                   ` | N     | Any server principal                                          | 
`SERVER_ROLE                        ` | N     | Server role                                                   | 
`SERVER_TRIGGER                     ` | N + D | Any (CLR, SQL) DDL (server) Trigger                           | depends on concrete object type
`SERVICE                            ` | N     | Service                                                       | 
`SERVICE_CONTRACT                   ` | N     | Service contract                                              | 
`SERVICE_MESSAGE_TYPE               ` | N     | Service message type                                          | 
`SERVICE_QUEUE                      ` | N     | Service Queue                                                 | 
`SQL_DATABASE_TRIGGER               ` | N + D | Assembly (CLR) DML or DDL database Trigger                    | assembly_class & assembly_method names
`SQL_FUNCTION                       ` | N + D | Any SQL function (scalar, inline table-valued, table valued   | Whole T-SQL Definition
`SQL_INLINE_TABLE_VALUED_FUNCTION   ` | N + D | SQL inline table valued function                              | Whole T-SQL Definition
`SQL_LOGIN                          ` | N     | SQL login                                                     | 
`SQL_SCALAR_FUNCTION                ` | N + D | SQL scalar function                                           | Whole T-SQL Definition
`SQL_SERVER_TRIGGER                 ` | N + D | Assembly (CLR) DML or DDL server Trigger                      | assembly_class & assembly_method names
`SQL_STORED_PROCEDURE               ` | N + D | SQL stored prcedure                                           | Whole T-SQL Definition
`SQL_TABLE_VALUED_FUNCTION          ` | N + D | SQL table valued function                                     | Whole T-SQL Definition
`SQL_TRIGGER                        ` | N + D | SQL DML or DDL (database or server) Trigger                   | Whole T-SQL Definition
`SQL_USER                           ` | N     | SQL user                                                      | 
`SSIS_ENVIRONMENT                   ` | N     |          SSIS Environment                                     |          
`SSIS_FOLDER                        ` | N     |          SSIS Folder in SSISDB                                |          
`SSIS_MSDB                          ` | N + D | Any Legacy SSIS related object in msdb                        | Depends on concrete object type
`SSIS_MSDB_FOLDER                   ` | N     | SSIS Folder in msdb                                           | 
`SSIS_MSDB_PACKAGE                  ` | N + D | SSIS Legacy Package in msdb                                   | Description, content of SSIS Package
`SSIS_PACKAGE                       ` | N + D | SSIS Package                                                  | Description
`SSIS_PACKAGE_VERSION               ` | N + D | SSIS Package iv all project versions (EXPLICIT)               | Description
`SSIS_PROJECT                       ` | N + D | SSIS Project                                                  | Description
`SSIS_VARIABLE                      ` | N + D | SSIS Environment Variable                                     | Description, Non sensitive values
`SSISDB                             ` | N + D | Any SSIS related object in SSISDB                             | Depends on concrete object type
`SYMMETRIC_KEY                      ` | N     | Symmetric key                                                 | 
`SYNONYM                            ` | N     | Synonym                                                       | 
`SYSTEM_COLUMN                      ` | N + D | Column of system and internal tables                          | T-SQL definition of computed columns
`SYSTEM_OBJECT                      ` | N + D | Any system objects (EXPLICIT)                                 | Depends on concrete object type
`SYSTEM_TABLE                       ` | N     | System table (EXPLICIT)                                       | 
`TABLE_TYPE                         ` | N     | Table type                                                    | 
`TRIGGER                            ` | N + D | Any (CLR, SQL) DML, DDL (database or server) Trigger          | depends on concrete object type
`TYPE                               ` | N     | Type                                                          | 
`UNIQUE_CONSTRAINT                  ` | N     | UNIQUE constraint                                             | 
`USER_TABLE                         ` | N     | Table (user-defined)                                          | 
`VIEW                               ` | N + D | View                                                          | Whole T-SQL Definition
`WINDOWS_GROUP                      ` | N     | Windows group user or login                                   | 
`WINDOWS_LOGIN                      ` | N     | Windows login                                                 | 
`WINDOWS_USER                       ` | N     | Windows user                                                  | 
`XML_SCHEMA_COLLECTION              ` | N     | XML schema collection                                         | 

### Search Scopes
Scope | Description 
---   | ---
N | Name
D | Definition

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Table schema to hold results

```SQL
CREATE TABLE #SearchResults(
     [DatabaseName]          nvarchar(128)   NULL       -- Database name of the match. In case of server scoped objects NULL
    ,[MatchIn]               varchar(10)     NOT NULL   -- Specifies whethe match was in NAME or in definition
    ,[ObjectType]            nvarchar(66)    NOT NULL   -- Type of object found
    ,[ObjectID]              varchar(36)     NOT NULL   -- ID of the object found
    ,[ObjectSchema]          nvarchar(128)   NULL       -- Object schema. NULL for not schema bound objects
    ,[ObjectName]            nvarchar(128)   NULL       -- Object name
    ,[ParentObjectType]      nvarchar(60)    NULL       -- Parent object type
    ,[ParentObjectID]        varchar(36)     NULL       -- Parent object ID
    ,[ParentObjectSchema]    nvarchar(128)   NULL       -- Parent object schema. NULL for not schema bound objects
    ,[ParentObjectName]      nvarchar(128)   NULL       -- Parent Object Name
    ,[ObjectCreationDate]    datetime        NULL       -- Object creation date if available
    ,[ObjectModifyDate]      datetime        NULL       -- Object modification date if available
    ,[ObjectPath]            nvarchar(max)   NULL       -- Path to the Object in SSMS Object Explorer
    ,[ObjectDetails]         xml             NULL       -- Objects details including definition for SQL modules
)
```