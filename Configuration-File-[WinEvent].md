These settings are only required if using `WinEvent` as an Alert Method.

## [WinEvent] Logname ##

The logname should be Application though this is configurable. If changed, be sure to update the `New-EventLog` command to reflect this change.

#### Example Value ####
```ini
LogName = Application
```

## [WinEvent] EntryType ##


Error|FailureAudit|Information|SuccessAudit|Warning
#### Example Value ####
```ini
EntryType = Warning
```

## [WinEvent] Source ##

By default WebsiteFailedLogins source isn't registered. To do so, run the following command to register WebsiteFailedLogins or choose your own.

#### Register Event Source ####

```powershell
New-EventLog -LogName Application -Source WebsiteFailedLogins
```

#### Example Value ####
```ini
Source = WebsiteFailedLogins
```

## [WinEvent] FailedLoginsPerIPEventId ##
Event Id when logging an IP that exceeds threshold FailedLoginsPerIP

#### Example Value ####
```ini
FailedLoginsPerIPEventId = 10
```

## [WinEvent] TotalFailedLoginsEventId ##

Event Id logged when all failed requests exceed threshold TotalFailedLogins

#### Example Value ####
```ini
TotalFailedLoginsEventId = 20
```