# sp_SSISResetConfiguration

Resets configuration of a Project/ObjectName/Parameter

## Usage

```SQL
sp_SSISResetConfiguration parameters
```

## Parameters

Parameter | Data Type | Description
--- | --- | ---
`@folder` | `nvarchar(128)` | Name of the Folder of the project to reset configuraions.<br>Folder is required and must exist.
`@project` | `nvarchar(128)` | Name of the Project to reset configuration.<br>Project is required and must exists.
`@object` | `nvarchar(260)` | Comma separated list of object names within project to reset configuration. Support LIKE [wildcards](#wildcards).<br>Object is optional and if provided then only configuration for that prticular objects will be reset.
`@parameter` | `nvarchar(128)` | Comma separated list of parameter names within project to reset configuration. Support LIKE [wildcards](#wildcards).<br>Parameter is optional and if provided then only configuration for that parameter are reset.<br>When `@parameter` is provided and `@objec`t not, then all parameters with that particular name are reset within the project configurations.
`@listOnly` | `bit` | Specifies whether only list of parameters to be reset will be printed and no actual reset will happen. Default is 0

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding