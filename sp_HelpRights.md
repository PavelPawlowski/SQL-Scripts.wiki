# sp_HelpRights

Lists database objects Rights assignment overview.

It lists all Rights assignments to individual database principals, even those granted through hierarchy of roles membership and not directly visible for particular database principal.

## Usage

```SQL
sp_HelpRights [parameters]
```

## Parameters

Parameter | Description
--- | ---
`@databases` | Comma separated list of databases to retrieve permissions. Supports [wildcards](#wildcards). Default `NULL` represents current database.
`@principals` | Comma separated list of database principal names for which the permissions should be retrieved. Supports [wildcards](#wildcards). Default `NULL` represents all grantees.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Samples
```SQL
sp_HelpRights                       -- Processes rights for current database
sp_HelpRights '%'                   -- Processes rights for all databases
sp_HelpRights '%,-m%'               -- Processes rights for all databases except databases starting with m
sp_HelpRights 'DBA, User%, -User1%' -- Processes rights for database [DBA] and all databases starting with User but not starting with User1
sp_HelpRights @principals='R%'      -- Processes rights for current database and displays rights for all database principals starting with R
sp_HelpRights '?'                   -- Prints  help
```
## Output Table Structure

```SQL
--Table structure for output collection
CREATE TABLE #rightsHelp (
  	 [DatabaseName]                          nvarchar(128)   NULL       --Name of the database
	,[PermissionOjectType]                   nvarchar(60)    NULL       --Type of the Permission object
	,[DatabaseObjectType]                    nvarchar(60)    NOT NULL   --Type of the Database object with which the permission is associated
	,[DatabaseObjectSchemaName]              sysname         NULL       --Schema name for schema bound database objects
	,[DatabaseObjectName]                    sysname         NULL       --Database object to which the permission is related
	,[ColumnID]                              int             NOT NULL   --ID of column in case the permission is related to a column
	,[DatabasePrincipalName]                 sysname         NULL       --Name of the database principal to which the permission is associated. The one to which the permission is finally granted or revoked.
	,[DatabasePrincipalTypeName]             nvarchar(60)    NULL       --Name of the database principal Type
	,[PermissionName]                        nvarchar(128)   NULL       --Name of the permission
	,[PermissionStateName]                   nvarchar(60)    NULL       --Name of the permission state GRANT,DENY,..
	,[GranteePrincipalName]                  sysname         NULL       --Database principal to which the permission is originally granted/denied.
	,[GranteePrincipalTypeName]              nvarchar(60)    NULL       --Type of the grantee principal
	,[PermissionInheritancePath]             nvarchar(max)   NULL       --The complete inheritance path from the Grantee to the DatabasePrincipal
	,[ServerPrincipalName]                   sysname         NULL       --Name of Server principal corresponding to database principal if available
	,[GrantedByDatabasePrincipalName]        sysname         NULL       --Name of the database principal which granted the permission to the grantee
	,[GrantedByDatabasePrincipalTypeName]    nvarchar(60)    NULL       --Type of the database principal which granted the permission to the grantee
	,[DatabaseID]                            smallint        NULL       --ID of the database
	,[DatabaseObjectSchemaID]                int             NULL       --ID of the schema for the schema bound objects
	,[DatabaseObjectID]                      int             NOT NULL   --ID of the database object with which the permission is associated
	,[DatabasePrincipalID]                   int             NULL       --ID of the database principal to which the permission is associated. The one to which the permission is finally granted.
	,[DatabasePrincipalType]                 char(1)         NULL       --Type of the database principal
	,[PermissionType]                        char(4)         NOT NULL   --Type of the permission
	,[PermissionState]                       char(1)         NOT NULL   --State of the permission
	,[GranteePrincipalID]                    int             NOT NULL   --ID of the grantee database principal
	,[GranteePrincipalType]                  char(1)         NULL       --Type of the grantee database principal
	,[ServerPrincipalID]                     int             NULL       --ID of the server principal associated with the database principal if available
	,[GrantedByDatabasePrincipalID]          int             NOT NULL   --ID of the database principal by which the permission was granted/denied
	,[GrantedByDatabasePrincipalType]        char(1)         NULL       --Type of the database principal by which the permission was granted/denied
);
```