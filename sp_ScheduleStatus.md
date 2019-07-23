# sp_ScheduleStatus

Stored procedure allows easy generation of scripts for setting status of agent schedules.
Useful during maintenance breaks to generate script for disabling all active schedules and their easy re-enabling by simple parameter change.

## Usage

```SQL
sp_ScheduleStatus [parameters]
```

## Parameters

Parameter | Description
--- | ---
`@filter` | Comma separated list of agent schedule names to be printed. When not provided, all schedules are scripted. Supports [wildcards](#wildcards).
`@status` | Status of the schedules to be scripted: <ul><li>`1` = Enabled</li><li>`0` = Disabled</li><li>`NULL` = Both disabled and enabled</li></ul>
`@job` | Comma separated list of aget job names. When provided then only schedules for jobs with matching names are scripted. Supports [wildcards](#wildcards).
`@category` | Comma separated list of job category names. When provided then only schedules for jobs belonging to matching category names are scripted. Supports [wildcards](#wildcards).
`@scriptName` | Specifies whether @name should be used instead of @schedule_id when scripting schedules. Default `0` uses @schedule_id for job identification.


`@filter`, `@status`, `@job` and `@category` parametgers are combined with AND when provided together.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.
