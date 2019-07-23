# sp_JobStatus

Stored procedure allows easy generation of scripts for setting status of agent jobs.
Useful during maintenance breaks to generate script for disabling all active jobs and their easy re-enabling by simple parameter change.

## Usage

```SQL
sp_JobStatus [parameters]
```

## Parameters

Parameter | Description
--- | ---
`@filter` | Comma separated list of agent job schedule names to be scripted. When not provided, all schedules are scripted. Supports [wildcards](#wildcards).
`@status` | Status of the jobs to be scripted: <ul><li>`1` = Enabled</li><li>`0` = Disabled</li><li>`NULL` = Both disabled and enabled</li></ul>
`@category` | Comma separated list of job category names. When provided then only jobs belonging to matching category names are scripted. Supports [wildcards](#wildcards).
`@scriptName` | Specifies whether @job_name should be used instead of @job_id when scripting jobs. Default `0` uses @job_id for job identification.

`@filter`, `@status` and `@category` parametgers are combined with AND when provided together.

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.
