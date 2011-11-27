# One Time Scripts

## Folders  
* RunAfterCreateDatabase - **New in v0.8.5!**
* Up
* Down
  
Scripts that are found in the up (or down when that is implemented) are one time scripts. That means they are only ever run once.

## What goes in the Up Folder?

1. DDL (schema changes - database structure)  
1. DML (inserts/updates/deletes)  
  
## How does the order work?
  
RoundhousE always runs files in order alphabetically.
  
## Errors
If there is a change to a one time script and the migrator is run, RH will determine you have changed that file and will shut down immediately with errors.  That being said, there is a configuration setting to allow you to still run with warnings. Although not recommended, RH tries not to be a tool that constrains users.  
See [[ConfigurationOptions]] under **Switches** `WarnOnOneTimeScriptChanges`

## Related
See [[AnyTimeScripts]]  