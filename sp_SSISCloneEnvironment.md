# sp_SSISCloneEnvironment

Generates script for clonning  SSIS environment variables.

Multiple environments from multiple folders can be scripted at a time.

Variables can be filtered by names as well as values.

## Usage

```SQL
sp_SSISCloneEnvironment parameters
```

## Parameters

Parameter | Data Type | Descriptin
--- | --- | ---
`@folder` | `nvarchar(max)` | Comma separated list of environment folders. Supports [wildcards](#wildcards)<br>Variables from environments in matching folders will be scripted
`@environment` | `nvarchar(max)` | Comma separated lists of environments.  support [wildcards](#wildcards)<br>Variables from all environment matching the condition will be scripted.
`@variables` | `nvarchar(max)` | Comma separated lists of environment variables to script. Supports [wildcards](#wildcards)<br>Only variables which name is matching pattern are scripted
`@destinationFolder` | `nvarchar(128)` | Pattern for naming Destination Folder. `%` in the destination folder name is replaced by the name of the source folder.<br>Allows easy cloning of multiple folders by prefixing or suffixing the `%` pattern.<br>It sets the default value for the script
`@destinationEnvironment` | `nvarchar(128)` | Pattern for naming destination Environment. `%` in the destination environment name is replaced by the source environment name.<br>Allows easy cloning of multiple folders by prefixing or suffixing the `%` pattern.<br>It sets the default value for the script
`@destinationFolderReplacements` | `nvarchar(max)` | Comma separated list of destination folder replacements.<br>Replacements are in format `OldVal1=NewVal1,OldVal2=NewVal2`.<br>Replacements are applied from left to right. This means if `OldVal2` is substring of `NewVal1` that substring will be replaced by the `NewVal2`.<br>Replacements are applied on the `@destinationFolder` after wildcards replacements.
`@destinationEnvironmentReplacements`  | `nvarchar(max)` | Comma separated list of destination environment replacements.Replacements are in format `OldVal1=NewVal1,OldVal2=NewVal2`.<br>Replacements are applied from left to right. This means if `OldVal2` is substring of `NewVal1` that substring will be replaced by the `NewVal2`.<br>Replacements are applied on the `@destinationEnvironment` after wildcards replacements.
`@autoCreate` | `bit` | Specifies whether the destination Folder/Environment should be auto-created if not exists.<br>It sets default value for the script
`@overwrite` | `bit` |Specifies whether destination environment variables should be overwritten.<br> Sets default for the script
`@value` | `nvarchar(max)` | Comma separated list of environment variable values. Supports [wildcards](#wildcards). Only variables which value matches the provided pattern are scripted
`@exactValue` | `nvarchar(max)` | Exact value of variables to be matched. Have priority above `@value`. Only variables which value is exactly matching the `@exactValue` are scripted.
`@decryptSensitive` | `bit` | Specifies whether sensitive data should be decrypted.<br>**Caller must be member of `[db_owner]` or `[ssis_sensitive_access]` database role or member of `[sysadmin]` server role to be able to decrypt sensitive information.** `[ssis_sensitive_access]` database role is created by the script if not exists and by default `[ssis_admin]` role is added to the `[ssis_sensitive_access]` role.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.

## Samples

Clone all environments and its variables from folders starting with `'TEST'` or `'DEV'` but exclude all folder names ending with 'Backup'

```SQL
sp_SSISCloneEnvironment @folder = N'TEST%,DEV%,-%Backup' 
```

Clone variables from all folders and envrionments which name starts with OLEDB_ and ends with _Password and containing value "AAA" or "BBB"

```SQL
sp_SSISClonenvironment
    @folder         = '%'
    ,@environment   = '%'
    ,@variables     = 'OLEDB_%_Password'
    ,@value         = 'AAA,BBB'
```    

Clone all Environmens and variables from all folders starting with `'DEV_'`. Destination folders will contain suffix `'_Copy'` and Environments will be prefixed by `'Clone_'`

Sensitive information will be decrypted into the script. Destination Folders and Environment will be automatically created if they do not exits.

In case variable in destination environment already exists its value will be overwritten

```SQL
sp_SSISCloneEnvironment
    @folder                     = 'DEV_%'
    ,@environment               = '%'
    ,@destinationFolder         = '%_Copy'
    ,@destinationEnvironment    = 'Clone_%'
    ,@autoCreate                = 1
    ,@owerwrite                 = 1
    ,@decryptSensitive          = 1
```