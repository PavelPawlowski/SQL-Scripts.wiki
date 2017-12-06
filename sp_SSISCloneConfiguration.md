# sp_SSISCloneConfiguration

Clones SSIS Project configurations from one or multiple projects

Allows scripting of the configurations for easy transfer among environments.

## Usage

```SQL
sp_SSISCloneConfiguration parameters
```

## Parameters

Parameter | Data Type | Description
--- | --- | ---
`@folder` | `nvarchar(max)` | Comma separated list of project folders to script configurations. Supports [wildcards](#wildcards)<br>Configurations for projects in matching folders will be scripted
`@project` | `nvarchar(max)` | Comma separated list of projects to script configurations. Support [wildcards](#wildcards)<br>Configurations for matching projects will be scripted
`@object` | `nvarchar(max)` | Comma separated list of source objects which parameter configuration should be cloned. Supports [wildcards](#wildcards).<br>Configurations for matching objects will be scripted.
`@parameter` | `nvarchar(max)` | Comma separated list of parameter names which configuration should be cloned. Supports [wildcards](#wildcards).<br>Configurations for matching parameters will be scripted.
`@cloneReferences` | `bit` | Specifies whether to clone references to environments.
`@cloneReferencedEnvironments` | `bit` | Specifies whether to clone referenced environments. If enabled then also complete referenced environments with all variables will be scripted.
`@destinationFolder` | `nvarchar(128)` | Pattern for naming Destination Folder. `%` in the destination folder name is replaced by the name of the source folder.<br>Allows easy cloning of multiple folders by prefixing or suffixing the `%` pattern.<br>It sets the default value for the script.
`@destinationProject` | `nvarchar(128)` | Pattern for naming destination Project. `%` in the destination project name is replaced by the source project name.<br>Allows easy cloning of multiple project configurations by prefixing or suffixing the `%` pattern.<br>It sets the default value for the script
`@destinationEnvironment` | `nvarchar(128)` | Pattern for naming destination Environment. `%` in the destination environment name is replaced by the source environment name.
`@destinationFolderReplacements` | `nvarchar(max)` | Comma separated list of destination folder replacements.<br>Replacements are in format `OldVal1=NewVal1,OldVal2=NewVal2`.<br>Replacements are applied from left to right. This means if `OldVal2` is substring of `NewVal1` that substring will be replaced by the `NewVal2`.<br>Replacements are applied on the `@destinationFolder` after wildcards replacements. **Replacements are applied on both destination folder names as well as on referenced environment folder names.**
`@destinationEnvironmentReplacements`  | `nvarchar(max)` | Comma separated list of destination environment replacements.Replacements are in format `OldVal1=NewVal1,OldVal2=NewVal2`.<br>Replacements are applied from left to right. This means if `OldVal2` is substring of `NewVal1` that substring will be replaced by the `NewVal2`.<br>Replacements are applied on `@destinationEnvironment` after wildcards replacements.
`@decryptSensitive` | `bit` | Specifies whether sensitive data should be decrypted.<br>**Caller must be member of `[db_owner]` or `[ssis_sensitive_access]` database role or member of `[sysadmin]` server role to be able to decrypt sensitive information.** `[ssis_sensitive_access]` database role is created by the script if not exists and by default `[ssis_admin]` role is added to the `[ssis_sensitive_access]` role.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Samples:

Clone all Configurations for all projects from folders starting with `'TEST'` or `'DEV'` but exclude all folder names ending with `'Backup'`

```SQL
sp_SSISCloneConfiguration @folder = N'TEST%,DEV%,-%Backup' 
```

Clone Configurations for all projects from all folders. Script only configuration for parameters which name starts with `OLEDB_` and ends with `_Password`.
Sensitive values will be revealed.

```SQL
sp_SSISCloneConfiguration
    @folder             = '%'
    ,@parameter         = 'OLEDB_%_Password'
    ,@decryptSensitive  = 1
```