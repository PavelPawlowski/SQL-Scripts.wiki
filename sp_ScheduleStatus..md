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

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.
