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
        private static bool _isThisInitialDevelopment = true;
        private static string _nameOfInitialScript = "0001_CreateTables_NH.sql";
        private static string _nameOfUpdateScript = "0002_AlterTables_NH.sql";

        private static string _databaseName = "__REPLACE__";
        private static string _pathToSqlScripts = @"..\..\..\__REPLACE__";
        private static string _repositoryPath = "__REPLACE__";

        private static bool _restoreDuringMaintenance = true;
        private static string _pathToRestore = @"\\__REPLACE__.bak";

        //Note: Add a reference to the project that has the Mappings/Conventions
        private static string _mappingsAssemblyPath = @".\__REPLACE__.dll";
        private static string _conventionsAssemblyPath = @".\__REPLACE__.dll";
```  

1.   