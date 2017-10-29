# sp_SSISMapEnvironment

Maps Project/Object configuration parameters to corresponding Environment variables

Mapping is done on parameter and variable name as well as data type.

## Usage

```SQL
sp_SSISMapEnvironment parameters
```

## Parameters

Parameter | Data Type | Description
--- | --- | ---
`@folder` | `nvarchar(128)` | Name of the Folder of the project to reset configurations.<br>Folder is required and must exist.
`@project` | `nvarchar(128)` | Name of the Project to reset configuration.<br>Project is required and must exists.
`@environment` | `nvarchar(128)` | Name of the environment to be mapped
`@object` | `nvarchar(260)` | Comma separated list of object names within project to include in matching.<br>Supports LIKE [wildcards](#Wildcards).<br>Object is optional and if provided then only matching for that particular objects will be done.
`@parameter` | `nvarchar(128)` | Comma separated list of parameter names within project to include in matching.<br>Supports LIKE [wildcards](#Wildcards).<br>Parameter is optional and if provided then only matching for that parameters will be done.<br>When `@parameter` is provided and `@object` not, then all parameters with that particular name are are included in matching.
`@environmentFolder` | `nvarchar(128)` | Name of the environment folder to be mapped. When null, then the project folder is being used<br>Also when NULL then eventual Reference is created as relative reference to environment in the project folder.<br>If Provided then the absolute reference to environment in that folder is created.
`@setupReference` | `bit` | Specifies whether reference to the Environment should be setup on the Project
`@PrintOnly` | `bit` | Indicates whether the script will be printed only or printed and executed. Default value is 1.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding