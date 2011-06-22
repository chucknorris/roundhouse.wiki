# Anytime Scripts

## Functions/Views/Sprocs/etc
Anytime scripts are scripts that are run anytime they have changes. That means RH automatically detects new files and changs in files and runs when it finds changes.  


## How should I structure my scripts?

There are two methods to structure your scripts.  

1. Drop/Create - this methodology will destroy permissions, but is easier to implement. If you are using this method, be aware that you will be dropping any item level permissions and will need to reapply them after you run.  
1. Create If Not Exists / Alter - this method is better for making non-permission destructive changes.


## Related
See [[OneTimeScripts]]  
See [[EveryTimeScripts]]