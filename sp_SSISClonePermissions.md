# sp_SSISClonePermissions

Clones permissions on objects in SSISDB catalog.
Allow easy scripting of existing granular permission on Folder, Projects and Environments.

## Usage

```SQL
sp_SSISClonePermissions parameters
```

## Parameters

Parameter | Data Type | Default Value | Description
--- | --- | --- | --- 
`@folder` | `nvarchar(max)` | `NULL` | Comma separated list of folders to script Permissions. Supports [wildcards](#wildcards)
`@object` | `nvarchar(max)` | `%` | Comma separated list of object names (project or environment). Supports [wildcards](#wildcards)
`@type` | `nvarchar(MAX)` | `FOLDER,PROJECT,ENVIRONMENT` | Comma separate list of object types to script permissions.<br>Currently Supports FOLDER, PROJECT and ENVIRONMENT
`@targetFolderName` | `nvarchar(128)` | `%` | Defines the target folder name. The `%` wildcard is replaced by the original folder name
`@targetObjectName` | `nvarchar(128)` | `%` | Defines the target object name. The % wildcard is replaced by the original object name.<br>It is shared for both Project and Environment names.For different names of projects and environments it is necessary to script permissions for those separately.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Samples

Clones permission for all folders and projects and environments.

```SQL
sp_SSISClonePermission
     @folder      = '%' 
```

Clones permission for all folders and projects and environments in that folders which name starts with `DEV_`

```SQL
sp_SSISClonePermission
     @folder      = 'DEV_%' 
```

Clone permission for projects and environments from all folders. Only permissions for projects and environments which name starts with `DEV_` but not ending by `_copy` will be cloned.

```SQL
sp_SSISClonePermission
     @folder      = '%' 
     ,@object           = 'DEV_%,-%_copy'
     ,@type             = 'PROJECT,ENVIRONMENT'
```