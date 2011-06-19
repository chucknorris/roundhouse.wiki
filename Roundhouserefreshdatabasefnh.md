# RoundhousE + NHibernate == Rebuild Your Database without leaving Visual Studio!   

## Set up
  
1. Create a console application  
1. Make it x86.  
1. Use NuGet to install `roundhouse.refreshdatabase.fnh`.  
1. Set the start up program to `RefreshDatabase.Main()`.  
1. Add a project reference to your application's DLL that has the Fluent Mappings (and/or HBMs)  
1. OPTIONAL: Add a project reference to your application's DLL that has the conventions (could be the same as the step above).    
1. Set up the following code:  
```c#
private static bool _isThisInitialDevelopment = true; //are you in greenfield or have you been to production?
private static string _nameOfInitialScript = "0001_CreateTables_NH.sql"; //name of the script that will be created by nhibernate SchemaExport
private static string _nameOfUpdateScript = "0002_AlterTables_NH.sql"; //name of the script that will be created by NH Schema Update. This one will change names the most over the lifetime of the project.
//roundhouse information
private static string _databaseName = "__REPLACE__"; //name of your database - installs to local default instance
private static string _pathToSqlScripts = @"..\..\..\__REPLACE__"; //This is the path to your scripts folder where Up/Views/Functions/Sprocs are the next folder below
private static string _repositoryPath = "__REPLACE__"; //The path to your source control repository. Used only for information sake.
//restore 
private static bool _restoreDuringMaintenance = true;
private static string _pathToRestore = @"\\__REPLACE__.bak";
//Note: Add a reference to the project that has the Mappings/Conventions
private static string _mappingsAssemblyPath = @".\__REPLACE__.dll";
private static string _conventionsAssemblyPath = @".\__REPLACE__.dll";
```
1. Then right click on the project and select Debug -> Start.