# RoundhousE + NHibernate == Rebuild Your Database without leaving Visual Studio!   

## Set up
  
1. Create a console application  
1. Make it x86.  
1. Use NuGet to install `roundhouse.refreshdatabase.fnh`.  
1. Set the start up program to `RefreshDatabase.Main()`.  
1. Add a project reference to your application's DLL that has the Fluent Mappings (and/or HBMs)  
1. OPTIONAL: Add a project reference to your application's DLL that has the conventions (could be the same as the step above).  