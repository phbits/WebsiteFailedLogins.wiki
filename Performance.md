The greatest performance impact on this module is providing Logparser gigabytes upon gigabytes of logs. This can easily happen since logparser recursively searches the provided [LogPath](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWebsite%5D#website-logpath). 

To address this issue, practice good log maintenance. Place older logs in an archive allowing logparser to only scan what's necessary. Doing so will greatly improve performance.

At a minimum, logparser needs access to logs since [StartTime](https://github.com/phbits/WebsiteFailedLogins/wiki/Configuration-File-%5BWebsite%5D#website-starttime) to the most current.

