# SSISDB

Scripts related to SSIS and SSISDB operations analysis and maintenance.

## [sp_ssisdb](sp_ssisdb)

Stored procedure provides information about operations in ssisdb.
It is a tool for easy (and advanced) analysis of what is going on on SSIS Server.

## [sp_SSISListEnvironment](sp_SSISListEnvironment)

Stored procedure allows easy listing of environment variables and their values.
Allows decryption of encrypted variable values.

## [sp_SSISCloneEnvironment](sp_SSISCloneEnvironment)

Stored procedure for cloning SSIS server variables from one environment to another.
It supports generation of easily reusable scripts for replication of the SSIS Server variables among environments.

## [sp_SSISCloneConfiguration](sp_SSISCloneConfiguration)

Stored procedure cones SSIS project configuration from one project to another.
Allows simple scripting of exiting configuration for easy transfer among environments or backup purposes.

## [sp_SSISClonePermissions](sp_SSISClonePermissions)

Stored procedure clones permissions on objects in SSISDB catalog.
Allows easy scripting of existing granular permissions on Folders, Project and Environments.

## [sp_SSISCloneProject](sp_SSISCloneProject)

Stored procedure for cloning SSIS project(s) among folders and servers.
Allows simple deployment of projects among servers through linked servers.

## [sp_SSISMapEnvironment](sp_SSISMapEnvironment)

Stored procedure maps Project/Object configuration parameters to corresponding Environment variables.
Mapping is done on parameter and variable name as well as data type.

## [sp_SSISResetConfiguration](sp_SSISResetConfiguration)

Stored procedure allows easy reset of Project/Object/Parameter configuration values.

## [sp_ssisstat](sp_ssisstat)

Stored procedure to provide general statistics about SSIS packages execution

## [usp_cleanup_server_retention_window](usp_cleanup_server_retention_window)

Stored procedure to help cleanup SSIS logs during maintenance wihtout locking and escessive load on SSISDB and SSISDB transaction log.