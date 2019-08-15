# How to Install Powershell modules offline

  1. Create a repository on the install share for modules to be found by service machines
  1. Save-Modules from an online machine
  1. Copy-Item from the modules install share to the PSModulePath
  1. Publish-module to repository
  1. Enter-PSSession to install modules on remote machines

## Create a repository

Repositories are user specific. There are not registered in a system wide context. To create the repository first define the install share in the powershell ISE environment with a variable. Be sure your install share actually exists before creating the repository.  

```
$path = '\\Server\$install'  
Import-Module PowershellGet
$repo = @{   Name = 'MyRepository'
             SourceLocation = $Path
             PublishLocation = $Path
             InstallationPolicy = 'Trusted'
          }
Register-PSRepository @repo
```

## Save modules from an online machine
Modules will have to be downloaded from the powershell gallery for DSC configuration script to work correctly. From an online machine use save-module command for required modules. This command will create a sub folder with the modules name within the folder and download any dependencies from a registered repository. Be sure your folder actually exists before saving. In this example we will use c:\dsc_modules.

```
$Modules = ('cDTC','ComputerManagementDSC','NetworkingDSC','xSystemSecurity')
foreach($module in $modules)
  {Save-Module -Name $module -Path c:\dsc_modules -repository PSGallery}
```

## Copy items from local machine to install share
Modules will have to be pushed to the install share machine $PSModulePath environmental variable before they can be published to repository. Microsoft recommends you use C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules. Be sure to use the -path parameter to match your particular source directory 

`env:$PSModulePath -split ';'`

To Move Files
```
Copy-Item -path c:\dsc_modules\* -destination C:\WINDOWS\system32\WindowsPowerShell\v1.0\Modules -recurse
```

## Publish Modules

```
Publish-Module -Name cDTC -Repository MyRepository
```

## Enter persistent session to install

The Enter-PSSession cmdlet starts an interactive session with a single remote computer. During the session the commands you type run on the remote computer as if you were directly on the remote computer. You can only have one interactive session at a time. Starting with powershell 6. it will be possible to establish a SSH tunnel.  Credentials can be specified with a parameter or inherited from local user by omitting. 

```
Enter-PSSession -computerName Server01
Install-module -name cdtc -repository MyRepository
```