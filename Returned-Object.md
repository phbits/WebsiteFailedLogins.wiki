The following object is returned by `Invoke-WebsiteFailedLogins`.

```powershell
[Hashtable] WebsiteFailedLogins 
{
    <key 'FailedLoginsPerIP'><value [hashtable]>
        <key '<ClientIP>'><value [hashtable]>
            <key 'ClientIP'>       <value [string]>
            <key 'FailedLogins'>   <value [string]>
            <key 'Sitename'>       <value [string]>
            <key 'IISLogPath'>     <value [string]>
            <key 'Authentication'> <value [string]>
            <key 'HttpResponse'>   <value [string]>
            <key 'UrlPath'>        <value [string]>
            <key 'Start'>          <value [string]>
            <key 'End~'>           <value [string]>
    <key 'TotalFailedLogins'><value [hashtable]>
        <key 'TotalFailedLogins'><value [string]>
        <key 'ClientIpList'>     <value [hashtable]>
            <key '<ClientIP>'><value [string]'FailedLoginCount'> # The key is the actual ClientIP
        <key 'Sitename'>         <value [string]>
        <key 'IISLogPath'>       <value [string]>
        <key 'Authentication'>   <value [string]>
        <key 'HttpResponse'>     <value [string]>
        <key 'UrlPath'>          <value [string]>
        <key 'Start'>            <value [string]>
        <key 'End~'>             <value [string]>
    <key 'HasError'><value [boolean]> # indicates if an error occurred.
    <key 'HasResults'><value [boolean]> # indicates if there are results.
    <key 'Configuration'><value [hashtable]> # configuration from ini file
        <key [string]><value [hashtable]>
    <key 'ErrorMessages'><value [object[]]> # array of error messages.
}
```
