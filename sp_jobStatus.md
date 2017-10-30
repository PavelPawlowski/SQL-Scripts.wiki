# sp_JobStatus

Stored procedure allows easy generation of scripts for setting status of agent jobs.
Useful during maintenance breaks to generate script for disabling all active jobs and their easy re-enabling by simple parameter change.

## Usage

```SQL
sp_jobstatus [parameters]
```

## Parameters

Parameter | Description
--- | ---
`@filter` | Comma separated list of agent job names to be printed. When not provided, all jobs are printed. Supports [wildcards](#wildcards).
`@job_status_to_script` | Status of the jobs to be printed: <ul><li>`1` = Enabled</li><li>`0` = Disabled</li><li>`NULL` = Both disabled and enabled</li></ul>

## Wildcards

Wildcards are standard wildcards `[%]` and `[_]` for the LIKE statement

Entries prefixed with `[-]` (minus) symbol are excluded form results and have priority over the non excluding.
