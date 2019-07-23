# usp_cleanup_server_retention_window

Cleanups SSIS logs during maintenance wihtout locking and escessive load on SSISDB and SSISDB transaction log.

## Usage

```SQL
sp_tblCreatePartitionFunction [parameters]
```

## Parameters

Parameter | Data Type | Default | Description
--------- | --------- | ------- | -----------
`@pfName` | `nvarchar(128)` | `NULL` | Partition function name
[`@rangeStart`](#range-parameters-specification) | `sql_variant` | `NULL` | Start of the Range. You should pass proper data type or string in proper format.
[`@rangeEnd`](#range-parameters-specification) | `sql_variant` | `NULL` | End of the Range. You should pass proper data type or string in proper format
`@boundaryType` | `nvarchar(5)` | `'RIGHT'` | Range Boundary Type (`RIGHT` or `LEFT`)
`@incrementValue` | `int` | `1` | Specifies how many increment units should be incremented in each step
`@incrementUnit` | `nvarchar(10)` | `'MONTH'` | Range Increment Type eg. `YEAR`, `MONTH`, `WEEK`, `ISO_WEEK`, `DAY`. Used only for date ranges.
`@useIntegerDates` | `bit` | `1` | Specifies whether dates should be interpreted as integers or as original range date data type in case of Dates
`@integerFormatType` | `tinyint` | `2` | Specifies how the int data type is being formatted: <ul><li>`1` = format is yyyymmdd</li><li>`2` = format using yyyxx(x) where xx(x) represents month, week or day</li></ul>
`@printScriptOnly` | `bit` | `1` | Specifies whether script should be printed or the function should be automatically created.

## Range parameters specification

`@rangeStart` and `@rangeEnd` can be passed also as strings to avoid declaration fo explicit variables for date parameters or for easy specification of integer data types.

If string value passed as `@rageStart` or `@rangeEnd` is convertible into a `datetime` data type, the `datetime` data type will be used for the partition function.

In addition a Format specifier can be used as first character of the string:
(`D` = date, `T` = datetime, `B` = bigint, `I` = int, `S` = smallint)

Range Specifier | Converted Data Type | Converted Value
--- | --- | ---
`'2016-01-01'` | `datetime` | `2016-01-01`
`'20160101'` | `datetime` | `2016-01-01`
`'D2016-01-01'` | `date` | `2016-01-01`
`'T2016-01-01'` | `datetime` | `2016-01-01`
`'B100'` | `bigint` | `100`
`'I100'` | `int` | `100`
`'S100'` | `smallint` | `100`