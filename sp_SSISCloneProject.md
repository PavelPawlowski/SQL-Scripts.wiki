# sp_SSISCloneProject

Clones a project or multiple projects from one or multiple folders to destination or destination folders.

Allows clonning of projects among different servers through linked servers.

For multi server clonning a source server has to have a linked server to destination.

User running the stored procedure has to have appropriate permissions in SSISDB catalog

## Usage

```SQL
sp_SSISCloneProject parameters
```

## Parameters

Parameter | Data Type | Description
--- | --- | ---
`@sourceFolder` | `nvarchar(max)` | Comma separated list of source folders. Supports [wildcards](#wildcards)
`@sourceProject` | `nvarchar(max)` | Comma separated list of source project names. Support [wildcards](#wildcards)
`@destinationFolder` | `nvarchar(128)` | Destination folder name.<br>`%` wildcard in the destination folder behaves differently than in `@sourceFolder` parameter<br>Each occurrence of the % wildcard is replaced by corresponding source folder name.<br>Default value `%` means the destination folder name is the same as source.<br>Wildcard can be utilized to prefix or suffix source folder names when cloning
`@destinationFolderReplacements` | `nvarchar(max)` | Comma separated list of destination folder replacements.<br>Replacements are in format `OldVal1=NewVal1,OldVal2=NewVal2`.<br>Replacements are applied from left to right. This means if `OldVal2` is substring of `NewVal1` that substring will be replaced by the `NewVal2`.<br>Replacements are applied on the `@destinationFolder` after wildcards replacements.
`@deployToExisting` | `bit` | Specifies whether to deploy new version to existing projects.<br>When enabled then if destination project with the same name already exists, then a new version is deployed to that project.<br>When not enabled, then an error is raised if the project with the same name exists in destination
`@autoCreateFolders` | `bit` | Specifies whether auto-create non existing folders.<br>When enabled, destination non-existing folders are automatically created.<br>When not enabled an error is printed in case destination folder does not exists. Default is 0.
`@infoOnly` | `bit` | Specifies whether only information about processed projects should be printed
`@destinationServer` | `nvarchar(128)` | Specifies destination linked server name for cross server deployment<br>When destination server is specified, user has to have appropriate permissions on destination server.<br>**RPC** has to be enabled for the linked server

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Samples

Clones all projects from all folders starting with `DEV_`
Destination folder names will be equal to source folder names with suffix `_Copy`

```SQL
sp_SSISCloneProject               
     @sourceFolder      = 'DEV_%' 
    ,@destinationFolder = '%_Copy'
```

Clones all projects except project starting with TMP from all folders starting with DEV_, but excluding all folders ending with `_temp`

Destination folder names will be equal to source folder names

Projects will be cloned to SSISDB catalog on server represented by Linked Server `TESTSRV`

```SQL
sp_SSISCloneProject                      
     @sourceFolder      = 'DEV_%,-%_temp'
    ,@sourceProject     = '%,-TMP%'      
    ,@destinationFolder = '%'
    ,@destinationServer = 'TESTSRV'   
```