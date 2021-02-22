When using standard out, the following object is returned.

```powershell
WebsiteFailedLogins 
{
  [Hashtable] FailedLoginsPerIP
      [String] Key      # ClientIP
      [Hashtable] Value # Details
          [String] FriendlyName
          [String] ClientIP
          [String] FailedLogins
          [String] Sitename
          [String] IISLogPath
          [String] Authentication
          [String] HttpResponse
          [String] UrlPath
          [String] Start
          [String] 'End~'
  [Boolean] HasError
  [Hashtable] Configuration
      [String] Key      # ini configuration section
      [Hashtable] Value # ini configuration details
  [System.Object[]] ErrorMessages
  [Hashtable] TotalFailedLogins
      [String] FriendlyName
      [String] TotalFailedLogins
      [String] Sitename
      [String] IISLogPath
      [String] Authentication
      [String] HttpResponse
      [String] UrlPath
      [String] Start
      [String] 'End~'
  [Boolean] HasResults
}
```
