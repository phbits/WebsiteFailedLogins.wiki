
`WebsiteFailedlogins.ini` is the configuration file used for this module. It can be named anything since it is specified when launching `Invoke-WebsiteFailedLogins`. Recommend including the `s-sitename` value in the filename to distinguish it from other configurations.

#### Example ####
```
WebsiteFailedLogins-W3SVC1.ini
```

Each setting is described in detail under its section header.

* [[Website]](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWebsite%5D)
* [[Logparser]](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BLogparser%5D)
* [[Alert]](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BAlert%5D)
* [[Smtp]](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BSmtp%5D)
* [[WinEvent]](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWinEvent%5D)

# Configuration File Functions #

The following two functions are available in this module and aimed at working with the default configuration file.

## Get-WebsiteFailedLoginsDefaultConfiguration ##

Gets the WebsiteFailedLogins default configuration file.

#### Example ####
```powershell
Get-WebsiteFailedLoginsDefaultConfiguration
```



## Copy-WebsiteFailedLoginsDefaultConfiguration ##

Copies the default configuration file to the destination folder.

#### Example ####
```powershell
# copies default config to current folder
Copy-WebsiteFailedLoginsDefaultConfiguration

Copy-WebsiteFailedLoginsDefaultConfiguration -DestinationFolder D:\Folder\
```