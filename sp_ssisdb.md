# sp_ssisdb

Stored procedure provides information about operations in ssisdb.
It is a tool for easy (and advanced) analysis of what is going on on SSIS Server.

## Usage

`sp_ssidb [params]`

## Parameters

Parameter | Description
--- | ---
[`@op`](#op-nvarcharmax--null) | Operator parameter - universal operator for setting large range of conditions and filters
[`@status`](#status---execution-statuses) | Comma separated list of execution statuses to return. Default NULL means all. See below for more details. Supports [LIKE filters](#like-filters).
[`@folder`](#folder) | Comma separated list of folder filters. Default NULL means no filtering. See below for more details.  Supports [LIKE filters](#like-filters).
[`@project`](#project) | Comma separated list of project filters. Default NULL means no filtering. See below for more details.  Supports [LIKE filters](#like-filters).
[`@package`](#package) | Comma separated list of package filters. Default NULL means no filtering. See below for more details.  Supports [LIKE filters](#like-filters).
[`@msg_type`](#msg_type---message-types) | Comma separated list of Message types. When not provided, then for in row data a default combination of `ERROR`, `TASK_FAILED` is being used.
[`@event_filter`](#event_filter) | Comma separated list of event [LIKE filters](#like-filters). Used only for detailed results filtering
[`@phase_filter`](#phase_filter) | Comma separated list of phase [LIKE filters](#like-filters). Used only for detailed results filtering
[`@task_filter`](#task_filter) | Comma separated list of task [LIKE filters](#like-filters). Used only for detailed results filtering
[`@subcomponent_filter`](#subcomponent_filter) | Comma separated list of sub-component [LIKE filters](#like-filters). Used only for detailed results filtering.
[`@package_path`](#package_path) | Comma separated list of package_path [LIKE filters](#like-filters). Used only for detailed results filtering
[`@execution_path`](#execution_path) | Comma separated list of execution_path [LIKE filters](#like-filters). Used only for detailed results filtering
[`@msg_filter`](#msg_filter) | Comma separated list of message [LIKE filters](#like-filters). Used only for detailed results filtering
[`@src_component_name`](#src_component_name) | Comma separated list of source component [LIKE filters](#like-filters). Used only for detailed results filtering in `execution_data_statistics` result set.
[`@dst_component_name`](#dst_component_name)  | Comma separated list of destination component [LIKE filters](#like-filters). Used only for detailed results filtering in `execution_data_statistics` result set.
---

## **`@op`** `nvarchar(max) = NULL`

Space or comma separated list of operations parameters. Specifies operations, filtering and grouping of results produced by the stored procedure.

Operator | Description
------------------------- | ----------
`?` | Print this help
`iiiiiiiiiiiiii` | (integer values) Specifies range of execution_id(s) to return basic information. If single integer is provided, than executions starting with that id will be returned. In case of multiple integers, range between minimum and maximum id is returned.
`(L)AST:iiiii` | Optional Keyword which modifies output only to LAST iiiii records. The LAST records are returned per group. If `iiiii` is not provided then then last 1 execution is returned. If Keyword is missing the default LAST 100 records are retrieved
Date/Time <br>`hh:MM[:ss]`<br>`yyyy-mm-dd[Thh:MM[:ss]]` | If provided then executions since that Date/Time are returned. If multiple Date/Time values are provided then executions between MIN and MAX values are returned.<br><ul><li>If only time is provided then the time is interpreted as Time of current day</li><li>If only date is provided then it is interpreted as midnight of that day (`yyyy-mm-ddT00:00:00`)</li><li>When Date/Time is passed then time is separated by `T` from date. In that case hours have to be provided as two digits.</ul>
`START_TIME (ST)[_A\|_ASC]` |  Use Start Time for searching (By Default Create Time is used). Optional `[_A]` or `[_ASC]` modifier can be used to use Ascending Sorting. Default is Descending.
`END_TIME (ET)[_A\|_ASC]` | Use End Time for searching (By Default Create Time is used). Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`CREATE_TIME (CT)[_A\|_ASC]` | Use Create Time for searching. This is the default. Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`>\|>=\|<\|<=\|=dddddd` | Duration Specifier. If provided then only operations with duration corresponding to the specifier are returned. Multiple specifiers are combined with AND. If multiple durations are specified for the same specifier, MAX duration is used for `[>]` and `[>=]` and and MIN duration for `[<]`, `[<=]`, `[=]`. <br><br> **`dddddd`** - Specifies duration in one of below allowed formats: <ul><li>`hh:MM[:ss[.fff]]` - If only time is specified, it represents duration in hours, minutes, seconds and fraction of second.</li><li>`iiidhh:MM[:ss[.fff]]` - if `iii` followed by `d` specifies number of days. Followed by optional time in hour, minutes, seconds and fraction of seconds.</li></ul>
`PROCESS_ID(PID):iiiiii` | ProcessID Specifier. If provided, then only operations with specific process_id are returned. `iiiiii` is integer value representing process_id. Multiple declarations can be specified to filter for multiple process_ids.
`CALLER_NAME(CN):xxxxxxx` | Caller name specifier. If provided then only operations which caller corresponds to provided caller are returned. `xxxxxxx` represents the caller name. Multiple declarations can be specified to filter for multiple callers. Caller name supports [LIKE filters](#like-filters).
`STOPPED_BY(SB):xxxxxxx` | Stopped by specifier. If provided then only operations which were stopped by provided name are returned. `xxxxxxx` represents the name of the user who stopped the operation. Multiple declarations can be specified to filter for multiple users. Stopped By name supports [LIKE filters](#like-filters).
`(32B)IT` | Filter only 32 bit executions.
`(64B)IT` | Filter only 64 bit executions.
`MILLISECONDS(MS)` | Include duration in milliseconds (for Execution Component Phases it in nanoseconds)
`LOCAL_TIME(LT)` | Use Local Time in the TimeStamps - DATETIMEOFFSET is converted to DATETIME2(7)'
`PARAMS(PM)` | Include execution parameters in Execution Details. If `DECRYPT_SENSITIVE(DS)` is included, then sensitive values are decrypted.
`FOLDER (FLD)` | Optional keyword which specifies the result will be grouped by FOLDER. Number of last records is per folder.
`(P)ROJECT` | Optional keyword which specifies the result will be grouped by FOLDER, PROJECT. Number of last records is per project
`(E)XECUTABLE` | Optional keyword which specifies the result will be grouped by FOLDER, PROJET, EXECUTABLE. Number of last records is per EXECUTABLE
`MA(X):iiiii` | Optional keyword which specifies that when the LAST rows are returned per FOLDER, PROJECT, EXECUTABLE, then maximum of LAST `iiiii` rows will be retrieved and those grouped and returned as per above specification
`DECRYPT_SENSITIVE (DS)` | Decrypt sensitive information. If specified, sensitive data will be decrypted and the values provided. <br>**Caller must be member of `[db_owner]` or `[ssis_sensitive_access]` database role or member of `[sysadmin]` server role to be able to decrypt sensitive information**. `[ssis_sensitive_access]` database role is created by the script if not exists and by default `[ssis_admin]` role is added to the `[ssis_sensitive_access]` role.
`FOLDER_DETAILS(FD)` | Include detailed information about folder from which the executed package originates. Information is provided in form of xml in the `objects_details` column. Included is information about project and environments in the folder.
`PROJECT_DETAILS(PRD)` | Include detailed information about project from which the executed package originates. Information is provided in form of xml in the `objects_details` column. Included is information about project parameters and packages in the project. if `DECRYPT_SENSITIVE(DS)` is included, sensitive values are decrypted.
`OBJECT_DETAILS(OD)` | Include detailed information about the executed package. Information is provided in form of xml in the `objects_details` column. Included is information about package parameters. If `DECRYPT_SENSITIVE(DS)` is included, sensitive values are decrypted.
`AGENT_REFERENCES (AGR)` | Include information about Agent Jobs referencing the packages (Slow-downs the retrieval). Runs in caller context. Caller must have permissions to msdb.
`AGENT_JOB (AGT)` | If available, Retrieve information about agent Job which started the execution. (Slow-down the retrieval). Runs in caller context. Caller must have permissions to msdb.
`(V)ERBOSE:iiiiii` | Used to pass execution ID for which detailed overview should be provided. it has priority over the overview ranges. In case multiple integer numbers are provided, it produces verbose information for the maximum integer provided. If verbose is specified without any integer number, then verbose information is provided for the last operation.
`PACKAGE_EXECUTION_STATUS(PES):sss` | Package Execution Status Filter. `sss` is Comma separated list of the [`@status`](#status---execution-statuses) filters. For details see the @status filter below. It overrides the filters passed in the [`@status`](#status---execution-statuses) parameter as well as the inline status filter Modifiers below.
`(R)UNNING` | Filter Modifier applies RUNNING [`@status`](#status---execution-statuses) [`@status`](#status---execution-statuses) filter
`(S)UCCESS` | Filter Modifier applies SUCCESS [`@status`](#status---execution-statuses) [`@status`](#status---execution-statuses) filter
`(F)AILURE` | Filter modifier applies FAILURE [`@status`](#status---execution-statuses) [`@status`](#status---execution-statuses) filter
`(C)ANCELLED` | Filter modifier applies CANCELLED [`@status`](#status---execution-statuses) filter
`(U)NEXPECTED` | Filter modifier applies UNEXPECTED [`@status`](#status---execution-statuses)  filter
`CREATED(TD)` | Filter modifier applies CREATED [`@status`](#status---execution-statuses) filter
`(P)ENDING` | Filter modifier applies PENDING [`@status`](#status---execution-statuses) filter
`STOPPIN(G)` | Filter modifier applies STOPPING [`@status`](#status---execution-statuses) filter
`COMPLETED (CD)` | Filter modifier applies COMPLETED [`@status`](#status---execution-statuses) filter
`EXECUTED_PACKAGES (EP)` | Include information about executed packages per result in the overview list. (Slow-downs the retrieval)
`SORT_PACKAGES(SP):ccc,ooo` | Sort Executed packages list, where the `ccc,ooo` is comma separated list of the sort order specifies. Only one specifier for column and one for order can be provided at a time. It is applied on both Executed packages list in the verbose mode as well as on the in-row packages in the overview list<br>**Allowed sort order specifiers (ccc):** <br> <table><tr><th>Specifier</th><th>Description</th></tr><tr><td>`S,START,START_TIME`</td><td>sort by start_time (default)</td></tr><tr><td>`E,END,END_TIME`</td><td>sort by end_time</td></tr><tr><td>`N,NAME `</td><td>sort by name</td></tr><tr><td>`D,DUR,DURATION`</td><td>sort by duration</td></tr><tr><td>`R,RES,RESULT`</td><td>sort by result</td></tr><tr><td>`RC,RES_CODE,RESULT_CODE`</td><td>sort by result_code</td></tr></table><br>**Allowed sort order specifiers (ooo):** <br> <table><tr><th>Specifier</th><th>Description</th></tr><tr><td>`A,ASC,ASCENDING`</td><td>sort ascending</td></tr><tr><td>`DESC,DESCENDING`</td><td>sort descending (default)</td></tr></table>
`FILTER_PACKAGES(FP)` | Apply `@package` filter also on Executed Packages list in the verbose mode.
`EXECUTED_PACKAGES_RESULT(EPR):rrr` | Apply [Execution Result Filter](#execution-result-filters) on the Executed Packages List. `rrr` is comma separated list of [Execution Result Filter](#execution-result-filters). It is applied on both Executed Packages list in the verbose mode as well as on the in-row packages in the overview list.
`EXECUTABLE_STATISTICS(ES):iiiii` | Include executable statistics in the details verbose output. `iiiii` specifies max number of rows. If not provided then default 1000 rows are returned. `iiiii <0` = All rows are returned and is the same as not including the `iiiii` part.
`EXECUTABLE_STATISTICS_RESULT(ESR):rrr` | Apply [Execution Result Filter](#execution-result-filters) on the Executable Statistics list. `rrr` is a comma separated list of [Execution Result Filter](#execution-result-filters).
`EXECUTION_MESSAGES(EM):iiiii` | Include event messages details in the overview list and in detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.
`MESSAGE_KIND(MK):m` | Allows filtering the messages by message kind.<br>`m` is comma separated list of message kinds: `O` = Operation messages, `E` = Event messages. Default are both kinds.
`DETAILED_MESSAGE_TRACKING(DMT)` | Enables detailed messages tracking. This allows tracking of proper package and package path for log messages from scripts which are otherise logged under control package instead of package from which the message originated.
`MESSAGE_FILTER_EXECUTIONS(MFE)` | Enables filering of executions list by message filter. In this case the result of executions list is filtered by [`@msg_filter`](#msg_filter) and [`@msg_type`](#msg_type---message-types) parameters. Only executions containing message matching the filters are returned.
`EXECUTION_DATA_STATISTICS(EDS):iiiii` | Include Execution Data Statistics in the detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.
`EXECUTION_COMPONENT_PHASES(ECP):iiiii` | Include Execution Component Phases in the detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.

### `@op` samples

Sample | Description
--- | ---
`LAST:10` | Last 10 executions will be returned
`LAST:5 FOLDER` | Last 5 executions per folder will be returned
`LAST:10 PROJECT` | last 10 executions per folder/project will be returned
`E L6 EM EP` | last 6 executions per Executable (package) will be returned including overview of error messages and executed packages
`L:5 E S F` | last 5 executions per executable with status Success or Failure will be returned
`L:10 >00:15:30` | Last 10 executions with duration longer than 15 minutes and 30 seconds
`815350 815500` | Executions with `execution_id` between 815350 and 815500 are returned
`06:00:00` | All executions since 06:00:00 today will be returned
`06:00:00 12:30:00` |  All executions from today between 06:00:00 and 12:30:00 today will be returned
`2017-01-20T06:00:00 2017-01-21T13:35:00` | All executions between 2017-01-20 6:00:00 and 2017-01-21 13:35:00 will be returned
`2017-01-20T06:00:00 12:30:00` | All executions between 2017-01-20 06:00:00 and today 12:30:00 will be returned

---

## `@status` - Execution Statuses

Below list of execution statuses are available for filter:

Status Filter | Description
--- | ---
`CREATED(TD)` | Operation was created but not executed yet
`(R)UNNING` | Operation is running
`(S)UCCESS` | Operation ended successfully
`(F)FAILED` | Operation execution failed
`(C)CANCELLED` | Operation execution was cancelled
`(P)ENDING` | Operation was set for execution, but he execution is still pending
`(U)NEXPECTED` | Operation ended unexpectedly
`STOPPIN(G)` | Operation is in process of stopping
`COMPLETED(CD)` | Operation was completed

## `@msg_type` - Message Types

Below message filters are supported. By default `ERROR` and `TASK_FAILED` messages are included

Message Filter | Description
--- | ---
`(E)  ERROR` | error message
`(W)  WARNING` | warning message
`(F)  TASK_FAILED` | task failed message
`(I)  INFORMATION` | information message
`(PV) PRE_VALIDATE` | Pre validate message
`(TV) POST_VALIDATE` | Post validate message
`(PE) PRE_EXECUTE` | pre-execute message
`(TV) POST_EXECUTE` | post-execute message
`(P)  PROGRESS` | progress message
`(SC) STATUS_CHANGE` | status change message
`(QC) QUERY_CANCEL` | query cancel message
`(D)  DIAGNOSTICS` | diagnostics message
`(C)  CUSTOM` | custom message
`(DE) DIAGNOSTICS_EX` | extended diagnostics message (Fired when a child package is being executed. Message contains XML with parameters passed to child package)
`(ND) NON_DIAGNOSTICS` | non diagnostics message
`(VC) VARIABLE_VALUE_CHANGE` | variable value change message
`(U)  UNKNOWN` | represents unknown message type

## `@folder`

Comma separated list of Folder filters. When specified only executions of packages from projects belonging to provided folders list are shown.

Supports [LIKE filters](#like-filters). Default NULL means any folder.

## `@project`

Comma separated list of project filters. When specified, only executions of packages from projects matching the filter are shown.

All matching project cross belonging to folders specified by @folder parameter are used.

Supports [LIKE filters](#like-filters). Default NULL means any project.

## `@package`

Comma separated list of package filters. When specified only executions of packages whose name is matching the @package filer are shown.

Package are shown from all folders/projects matching the @folder/@project parameter.

Supports [LIKE filters](#like-filters). Default NULL means any package.

## `@event_filter`

Used only for detailed results filtering in VERBOSE mode.

Comma separated list of event filters. Only messages for events whose name is matching the filter are returned.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@phase_filter`

Used only for detailed results filtering in `VERBOSE` mode.
Comma separated list of phase filters. Only execution component phases which name is matching the filter are returned.
`EXECUTION_COMPONENT_PHASES(ECP)iiiii` has to be active for the filter to take effect.
Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@task_filter`

Used only for detailed results filtering in `VERBOSE` mode.

Comma separated lists of task filters. Only events, phases and messages for tasks which name is matching the filter are returned.  In messages it is applied on `source_name` field.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@subcomponent_filter`

Used only for detailed results filtering in `VERBOSE` mode.

Comma separated list of sub-component filters. Only messages for sub-components which name is matching the filter are returned.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@package_path`

Used only for detailed results filtering in `VERBOSE` mode.

Comma separated list of package paths. Only executable statistics and messages, execution component phases and execution data statistics which match the `@package_path` filter are returned.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@execution_path`

Used only for detailed results filtering in `VERBOSE` mode.

Comma separated list of package paths.Only executable statistics and messages, execution component phases and execution data statistics which match the `@execution_path` filter are returned.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@msg_filter`

Used for detailed results filtering in `VERBOSE` mode as well as filtering of the in-row event messages in xml format which are included by the `EVENT_MESSAGES(ME)` switch

Comma separated list of filters which are applied on the message body.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied.

## `@src_component_name`

Used only for detailed results filtering in VERBOSE mode.

Comma separated list of filters which are applied on field `source_component_name` for the `execution_data_statistics` result set and `source_name` for the `event_messages` result set.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied..

## `dst_component_name`

Used only for detailed results filtering in VERBOSE mode.

Comma separated list of filters which are applied on field `destination_component_name` for the `execution_data_statistics` result set.

Supports [LIKE filters](#like-filters). Default NULL means filter is not applied..

## Execution Result Filters
Execution result filters are filters which can be applied ont he execution lists providing execution results. Available filters are:

Filter       | Description
------------ | -----------
`(R)UNNING`  | Filter for Running result
`(S)UCCESS`  | Filter for Success result
`(F)AILURE`  | Filter for Failure result
`COMPLETION(CD)` | Filetr for Completion result
`(C)ancelled`     | Filter for Cancelled result

## LIKE Filters

LIKE filters allow passing comma separated list of filters.
Filter supports LIKE wildcard `%` and `_`.

Filter can be prefixed with `[-]` (minus symbol). In that case it means that matching results should be excluded. This has precedence.

### LIKE Samples

LIKE Sample         | Description
------------------- | -----------------------
`SC%,%IT` | Specifies that all matches starting with "SC" or ending with "IT" will be returned
`%SAP%` | Specifies that all matches containing "SAP" will be returned
`SC%,-%SAP%` | Specifies that all matches starting with "SC" but not containing "SAP" will be returned
`%,-%OnPost%` | Specifies that all matches except those containing "OnPost" will be returned