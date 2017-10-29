# sp_ssisdb

Stored procedure provides information about operations in ssisdb.
It is a tool for easy (and advanced) analysis of what is going on on SSIS Server.

## Usage

`sp_ssidb [params]`

## Parameters

* [`@op nvarchar(max) = NULL`](#op-nvarcharmax--null) - Operator parameter - universal operator for setting large range of conditions and filters
* `@status nvarchar(MAX) = NULL` - Comma separated list of execution statuses to return. Default NULL means all. See below for more details
* `@folder nvarchar(max) = NULL` - Comma separated list of folder filters. Default NULL means no filtering. See below for more details
* `@project nvarchar(max) = NULL`  --Comma separated list of project filters. Default NULL means no filtering. See below for more details
* `@package nvarchar(max) = NULL`  --Comma separated list of package filters. Default NULL means no filtering. See below for more details
* `@msg_type nvarchar(max) = NULL` - Comma separated list of Message types. When not provided, then for in row data a default combination of ERROR,TASK_FAILED is being used.
* `@event_filter nvarchar(max) = NULL` - Comma separated list of event LIKE filters. Used only for detailed results filtering
* `@phase_filter nvarchar(max) = NULL` - Comma separated list of phase LIKE filters. Used only for detailed results filtering
* `@task_filter nvarchar(max) = NULL` - Comma separated list of task LIKE filters. Used only for detailed results filtering
* `@subcomponent_filter nvarchar(max) = NULL` - Comma separated list of sub-component LIKE filters. Used only for detailed results filtering.
* `@package_path nvarchar(max) = NULL` - Comma separated list of package_path LIKE filters. Used only for detailed results filtering
* `@execution_path nvarchar(max)  = NULL` - Comma separated list of execution_path LIKE filters. Used only for detailed results filtering
* `@msg_filter nvarchar(max) = NULL` - Comma separated list of message LIKE filters. Used only for detailed results filtering

---

## **`@op`** `nvarchar(max) = NULL`

Space or comma separated list of operations parameters. Specifies operations, filtering and grouping of results produced by the stored procedure.

Operator | Description
------------------------- | ----------
`?` | Print this help
`iiiiiiiiiiiiii` | (integer values) Specifies range of execution_id(s) to return basic information. If single integer is provided, than executions starting with that id will be returned. In case of multiple integers, range between minimum and maximum id is returned.
`(`**`L`**`)ASTiiiii` | Optional Keyword which modifies output only to LAST iiiii records. The LAST records are returned per group. If `iiiii` is not provided then then last 1 execution is returned. If Keyword is missing the default LAST 100 records are retrieved
Date/Time <br>`hh:MM[:ss]`<br>`yyyy-mm-dd[Thh:MM[:ss]]` | If provided then executions since that Date/Time are returned. If multiple Date/Time values are provided then executions between MIN and MAX values are returned.<br><ul><li>If only time is provided then the time is interpreted as Time of current day</li><li>If only date is provided then it is interpreted as midnight of that day (`yyyy-mm-ddT00:00:00`)</li><li>When Date/Time is passed then time is separated by `T` from date. In that case hours have to be provided as two digits.</ul>
`START_TIME (`**`ST`**`)[_A\|_ASC]` |  Use Start Time for searching (By Default Create Time is used). Optional `[_A]` or `[_ASC]` modifier can be used to use Ascending Sorting. Default is Descending.
`END_TIME (`**`ET`**`)[_A\|_ASC]` | Use End Time for searching (By Default Create Time is used). Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`CREATE_TIME (`**`CT`**`)[_A\|_ASC]` | Use Create Time for searching. This is the default. Optional [_A] or [_ASC] modifier can be used to use Ascending Sorting. Default is Descending.
`>\|>=\|<\|<=\|=dddddd` | Duration Specifier. If provided then only operations with duration corresponding to the specifier are returned. Multiple specifiers are combined with AND. If multiple durations are specified for the same specifier, MAX duration is used for `[>]` and `[>=]` and and MIN duration for `[<]`, `[<=]`, `[=]`. <br><br> **`dddddd`** - Specifies duration in one of below allowed formats: <ul><li>`hh:MM[:ss[.fff]]` - If only time is specified, it represents duration in hours, minutes, seconds and fraction of second.</li><li>`iiidhh:MM[:ss[.fff]]` - if `iii` followed by `d` specifies number of days. Followed by optional time in hour, minutes, seconds and fraction of seconds.</li></ul>
`FOLDER (`**`FLD`**`)` | Optional keyword which specifies the result will be grouped by FOLDER. Number of last records is per folder.
`(`**`P`**`)ROJECT` | Optional keyword which specifies the result will be grouped by FOLDER, PROJECT. Number of last records is per project
`(`**`E`**`)XECUTABLE` | Optional keyword which specifies the result will be grouped by FOLDER, PROJET, EXECUTABLE. Number of last records is per EXECUTABLE
`MA(`**`X`**`)iiiii` | Optional keyword which specifies that when the LAST rows are returned per FOLDER, PROJECT, EXECUTABLE, then maximum of LAST `iiiii` rows will be retrieved and those grouped and returned as per above specification
`DECRYPT_SENSITIVE (`**`DS`**`)` | Decrypt sensitive information. If specified, sensitive execution parameters will be decrypted and the values provided
`AGENT_REFERENCES (`**`AGR`**`)` | Include information about Agent Jobs referencing the packages (Slow-downs the retrieval). Runs in caller context. Caller must have permissions to msdb.
`AGENT_JOB (`**`AGT`**`)` | If available, Retrieve information about agent Job which started the execution. (Slow-down the retrieval). Runs in caller context. Caller must have permissions to msdb.
`(`**`V`**`)ERBOSEiiiiii` | Used to pass execution ID for which detailed overview should be provided. it has priority over the overview ranges. In case multiple integer numbers are provided, it produces verbose information for the maximum integer provided. If verbose is specified without any integer number, then verbose information is provided for the last operation.
`(`**`R`**`)UNNING` | Filter Modifier applies RUNNING `@status` filter
`(`**`S`**`)UCCESS` | Filter Modifier applie SUCCESS `@statu`s` filter
`(`**`F`**`)AILURE` | Filter modifier applies FAILURE `@status` filter
`(`**`C`**`)ANCELLED` | Filter modifier applies CANCELLED `@status` filter
`(`**`U`**`)NEXPECTED` | Filter modifier applies UNEXPECTED `@status` filter
`CREATED(`**`TD`**`)` | Filter modifier applies CREATED `@status` filter
`(`**`P`**`)ENDING` | Filter modifier applies PENDING `@status` filter
`STOPPIN(`**`G`**`)` | Filter modifier applies STOPPING `@status` filter
`COMPLETED (`**`CD`**`)` | Filter modifier applies COMPLETED `@status` filter
`EXECUTED_PACKAGES (`**`EP`**`)` | Include information about executed packages per result in the overview list. (Slow-downs the retrieval)
`EXECUTABLE_STATISTICS(`**`ES`**`)iiiii` | Include executable statistics in the details verbose output. `iiiii` specifies max number of rows. If not provided then default 1000 rows are returned. `iiiii <0` = All rows are returned and is the same as not including the `iiiii` part.
`EXECUTION_MESSAGES(`**`EM`**`)iiiii` | Include event messages details in the overview list and in detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.
`EXECUTION_DATA_STATISTICS(`**`EDS`**`)iiiii` | Include Execution Data Statistics in the detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.
`EXECUTION_COMPONENT_PHASES(`**`ECP`**`)iiiii` | Include Execution Component Phases in the detailed verbose output. `iiiii` specifies max number of rows. If not provided then default 100 for overview and 1000 for details is used. For `iiiii < 0` = All rows are returned.
---
## LIKE Filters

LIKE filters allow passing comma separated list of filters.
Filter supports LIKE wildcards `%` and `_`.

Filter can be prefixed with `[-]` (minus symbol). In that case it means that matching results should be excluded. This has precedence.

### Samples

LIKE Sample         | Description
--------------------| -----------------------
`SC%,%IT`           | Specifies that all matches starting with "SC" or ending with "IT" will be returned
`%SAP%`             | Specifies that all matches containing "SAP" will be returned
`SC%,-%SAP%`        | Specifies that all matches starting with "SC" but not containing "SAP" will be returned
`%,-%OnPost%`       | Specifies that all matches except those containing "OnPost" will be returned