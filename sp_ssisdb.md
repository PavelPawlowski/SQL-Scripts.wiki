# sp_ssisdb

Stored procedure provides information about operations in ssisdb.
It is a tool for easy (and advanced) analysis of what is going on on SSIS Server.

## Usage

`sp_ssidb [params]`

## Parameters

`@op nvarchar(max) = NULL`  --Operator parameter - universal operator for setting large range of conditions and filters

`@status nvarchar(MAX) = NULL`  --Comma separated list of execution statuses to return. Default NULL means all. See below for more details

`@folder nvarchar(max) = NULL`  --Comma separated list of folder filters. Default NULL means no filtering. See below for more details

`@project nvarchar(max) = NULL`  --Comma separated list of project filters. Default NULL means no filtering. See below for more details

`@package nvarchar(max) = NULL`  --Comma separated list of package filters. Default NULL means no filtering. See below for more details

`@msg_type nvarchar(max) = NULL`  --Comma separated list of Message types. When not provided, then for in row data a default combination of ERROR,TASK_FAILED is being used.

`@event_filter nvarchar(max) = NULL`  --Comma separated list of event LIKE filters. Used only for detailed results filtering

`@phase_filter nvarchar(max) = NULL`  --Comma separated list of phase LIKE filters. Used only for detailed results filtering

`@task_filter nvarchar(max) = NULL`  --Comma separated list of task LIKE filters. Used only for detailed results filtering

`@subcomponent_filter nvarchar(max) = NULL`  --Comma separated list of sub-component LIKE filters. Used only for detailed results filtering.

`@package_path nvarchar(max) = NULL`  --Comma separated list of package_path LIKE filters. Used only for detailed results filtering

`@execution_path nvarchar(max)  = NULL`  --Comma separated list of execution_path LIKE filters. Used only for detailed results filtering

`@msg_filter nvarchar(max) = NULL`  --Comma separated list of message LIKE filters. Used only for detailed results filtering

## **`@op`** `nvarchar(max) = NULL`

Space or comma separated list of operations parameters. Specifies operations, filtering and grouping of results produced by the stored procedure.

Operator | Description
------------------------- | ----------
`?` | Print this help
`iiiiiiiiiiiiii` | (integer values) Specifies range of execution_id(s) to return basic information. If single integer is provided, than executions starting with that id will be returned. In case of multiple integers, range between minimum and maximum id is returned.
`(L)ASTiiiii` | Optional Keyword which modifies output only to LAST iiiii records. The LAST records are returned per group. If `iiiii` is not provided then then last 1 execution is returned. If Keyword is missing the default LAST 100 records are retrieved
Date/Time <br>`hh:MM[:ss]`<br>`yyyy-mm-dd[Thh:MM[:ss]]` | If provided then executions since that Date/Time are returned. If multiple Date/Time values are provided then executions between MIN and MAX values are returned.<br><ul><li>If only time is provided then the time is interpreted as Time of current day</li><li>If only date is provided then it is interpreted as midnight of that day (`yyyy-mm-ddT00:00:00`)</li><li>When Date/Time is passed then time is separated by `T` from date. In that case hours have to be provided as two digits.</ul>
`START_TIME (ST)[_A\|_ASC]` |  Use Start Time for searching (By Default Create Time is used). Optional `[_A]` or `[_ASC]` modifier can be used to use Ascending Sorting. Default is Descending.
`END_TIME (ET)[_A\|_ASC]` | Use End Time for searching (By Default Create Time is used). Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`CREATE_TIME (CT)[_A\|_ASC]` | Use Create Time for searching. This is the default. Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`>\|>=\|<\|<=\|=dddddd` | Duration Specifier. If provided then only operations with duration corresponding to the specifier are returned. Multiple specifiers are combined with AND. If multiple durations are specified for the same specifier, MAX duration is used for `[>]` and `[>=]` and and MIN duration for `[<]`, `[<=]`, `[=]`. <br> `dddddd` - Specifies duration in one of below allowed formats: <br> `hh:MM[:ss[.fff]]` - If only time is specified, it represents duration in hours, minutes, seconds and fraction of second.<br>`iiidhh:MM[:ss[.fff]]` - if `iii` followed by `d` specifies number of days. Followed by optional time in hour, minutes, seconds and fraction of seconts.
