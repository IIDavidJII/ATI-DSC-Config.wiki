# How to Install Powershell modules offline

  1. Create a repository on the install share for modules to be found by service machines
  1. Save-Modules from an online machine
  1. Copy-Item from the modules install share to the PSModulePath
  1. Publish-module to repository
  1. Enter-PSSession to install modules on remote machines

## Create a repository

Repositories are user specific. There are not registered in a system wide context. To create the repository first define the install share in the powershell ISE environment with a variable. Be sure your install share actually exists before creating the repository.  

`$path = '\\Server\$install'`

`Import-Module PowershellGet
 $repo = @{  Name = 'MyRepository'\
             SourceLocation = $Path\
  PublishLocation = $Path
  InstallationPolicy = 'Trusted'
          }
Register-PSRepository @repo`
