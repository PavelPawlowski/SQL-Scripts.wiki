# sp_CloneRights

Clones rights and/or group membership for specified database principals (user(s) or role(s))

## Usage

```SQL
[sp_CloneRights] parameters
```

## Parameters

Parameter | Data Type | Description
--- | --- | --- | ---
`@user` | `nvarchar(max)` | Comma separated list of database principals to script the rights. Supports [wildcards](#wildcards)
`@newUser` | `sysname` | New database principal to which copy rights. If `@newUser` is provided, `@user` must match exactly one database principal
`@database` | `nvarchar(max)` | Comma separated list of databases to be iterated and permissions scripted. Supports [wildcards](#wildcards)
[`@scriptClass`](#scriptclass) | `nvarchar(max)` | Comma separated list of permission classes to script. Default `NULL` = ALL
`@printOnly` | `bit` | <ul><li>`1` = (Default) script is printed on screen</li><li>`0` = script is printed on screen as well as executed.</li><li>`NULL` = script is only executed and not printed</li><li>When `@newUser` is not provided then it is always `1`</li></ul>

### `@ScriptClass`

Script Class | Description
--- | ---
`ROLES_MEMBERSHIP                   ` | Scripts roles membership
`DATABASE                           ` | Scripts permissions on Database
`SCHEMA                             ` | Scripts permissions on all schemas
`OBJECT                             ` | Scripts permissions on all schema scoped objects
`TABLE                              ` | Scripts permissions on user tables and/or table columns
`SYSTEM_TABLE                       ` | Scripts permissions on system tables and/or table columns. SYSTEM_TABLE must be explicitly specified
`VIEW                               ` | Scripts permissions on all views and/or view columns
`STORED_PROCEDURE                   ` | Scripts permissions on stored procedures
`SQL_STORED_PROCEDURE               ` | Scripts permissions on SQL stored procedures
`CLR_STORED_PROCEDURE               ` | Scripts permissions on CLR stored procedures
`EXTENDED_STORED_PROCEDURE          ` | Scripts permissions on Extended stored procedures. EXTENDED_STORED_PROCEDURE must be explicitly specified
`FUNCTION                           ` | Scripts permissions on all functions
`SQL_FUNCTION                       ` | Scripts permissions on all SQL functions
`CLR_FUNCTION                       ` | Scripts permissions on all CLR functions
`INLINE_FUNCTION                    ` | Scripts permissions on all inline table-valued functions
`SCALAR_FUNCTION                    ` | Scripts permissions on all scalar functions
`TABLE_VALUED_FUNCTION              ` | Scripts permissions on all table-valued functions
`SQL_SCALAR_FUNCTION                ` | Scripts permissions on all SQL scalar functions
`SQL_TABLE_VALUED_FUNCTION          ` | Scripts permissions on all SQL table-valued functions
`CLR_SCALAR_FUNCTION                ` | Scripts permissions on all CLR functions
`CLR_TABLE_VALUED_FUNCTION          ` | Scripts permissions on all CLR table-valued functions
`AGGREGATE_FUNCTION                 ` | Scripts permissions on all CLR aggregate functions
`SYNONYM                            ` | Scripts permissions on all synonyms
`SEQUENCE                           ` | Scripts permissions on all sequences
`DATABASE_PRINCIPAL                 ` | Scripts permissions on all database principals
`ROLE                               ` | Scripts permissions on all roles
`APPLICATION_ROLE                   ` | Scripts permissions on all application Roles
`DATABASE_ROLE                      ` | Scripts permissions on all database Roles
`USER                               ` | Scripts permissions on all users
`WINDOWS_GROUP                      ` | Scripts permissions on all Windows group users
`SQL_USER                           ` | Scripts permissions on all SQL users
`WINDOWS_USER                       ` | Scripts permissions on all Windows users
`CERTIFICATE_MAPPED_USER            ` | Scripts permissions on all certificate mapped users
`ASYMMETRIC_KEY_MAPPED_USER         ` | Scripts permissions on all asymmetric key mapped users
`TYPE                               ` | Scripts permissions on all Types
`ASSEMBLY                           ` | Scripts permissions on all assemblies
`XML_SCHEMA_COLLECTION              ` | Scripts permissions on all XML schema collections
`SERVICE_BROKER                     ` | Scripts permissions on all service broker related objects
`MESSAGE_TYPE                       ` | Scripts permissions on all message types
`SERVICE_CONTRACT                   ` | Scripts permissions on all service contracts
`SERVICE                            ` | Scripts permissions on all services
`REMOTE_SERVICE_BINDING             ` | Scripts permissions on all remote service bindings
`ROUTE                              ` | Scripts permissions on all routes
`FULLTEXT                           ` | Scripts permissions on all Fulltext related objects (catalogs and stoplists)
`FULLTEXT_CATALOG                   ` | Scripts permissions on all Fulltext catalogs
`FULLTEXT_STOPLIST                  ` | Scripts permissions on all Fulltext stoplists
`ENCRYPTION                         ` | Scripts permissions on all encryptions related objects
`SYMMETRIC_KEY                      ` | Scripts permissions on all symmetric keys
`ASYMMETRIC_KEY                     ` | Scripts permissions on all asymmetric keys
`CERTIFICATE                        ` | Scripts permissions on all certificates

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.