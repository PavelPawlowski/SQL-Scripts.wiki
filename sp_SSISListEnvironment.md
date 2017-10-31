# sp_SSISListEnvironment

Lists SSIS environment variables and allows seeing encrypted information.

## Usage

`sp_SSISListEnvironment parameters`

## Parameters

Parameter | Data Type | Description
--- | --- | ---
`@folder` | `nvarchar(max)` | Comma separated list of environment folders. Supports [wildcards](#wildcards).<br>Only variables from environment belonging to matched folder are listed
`@environment` | `nvarchar(max)` | Comma separated lists of environments.  Support [wildcards](#wildcards). <br>Only variables from environments matching provided list are returned.
`@variables` | `nvarchar(max)`| Comma separated lists of environment variables to list. Supports [wildcards](#wildcards).<br>Only variables matching provided pattern are returned
`@value` | `nvarchar(max)` | Comma separated list of environment variable values. Supports [wildcards](#wildcards).<br>Only variables wich value in string representaion matches provided pattern are listed.<br>Ideal when need to find all environments and variables using particular value. Eg. Updating to new password.
`@exactValue` | `nvarchar(max)` | Exact value of variables to be matched. Only one of `@exactvalue` or `@value` can be specified at a time
`@decryptSensitive` | `bit` | Specifies whether sensitive data should be decrypted.<br>**Caller must be member of `[db_owner]` or `[ssis_sensitive_access]` database role or member of `[sysadmin]` server role to be able to decrypt sensitive information.** `[ssis_sensitive_access]` database role is created by the script if not exists and by default `[ssis_admin]` role is added to the `[ssis_sensitive_access]` role.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding 

##Samples

List all environment varaibles from folders starting with 'TEST' or 'DEV' but exclude all folder names ending with 'Backup'

```SQL
sp_SSISListEnvironment 
    @folder = N'TEST%,DEV%,-%Backup'
```

List varaibles from all folders and evironments starting with OLEDB_ and ending with _Password and containing value "AAA" or "BBB"

```SQL
sp_SSISListEnvironment
    @folder         = '%'
    ,@environment   = '%'
    ,@variables     = 'OLEDB_%_Password'
    ,@value         = 'AAA,BBB'
```