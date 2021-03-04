When using standard out, the following object is returned.

```powershell
[Hashtable] WebsiteFailedLogins 
{
	<key 'FailedLoginsPerIP'><value [hashtable]>
		<key '<ClientIP>'><value [hashtable]>
	      	<key 'ClientIP'>		<value [string]>
			<key 'FailedLogins'>	<value [string]>
			<key 'Sitename'>	<value [string]>
			<key 'IISLogPath'>	<value [string]>
			<key 'Authentication'>	<value [string]>
			<key 'HttpResponse'>	<value [string]>
			<key 'UrlPath'>		<value [string]>
			<key 'Start'>		<value [string]>
			<key 'End~'>		<value [string]>
	<key 'TotalFailedLogins'><value [hashtable]>
		<key 'TotalFailedLogins'>	<value [string]>
		<key 'Sitename'>		<value [string]>
		<key 'IISLogPath'>		<value [string]>
		<key 'Authentication'>		<value [string]>
		<key 'HttpResponse'>		<value [string]>
		<key 'UrlPath'>			<value [string]>
		<key 'Start'>			<value [string]>
		<key 'End~'>			<value [string]>
	<key 'HasError'><value [boolean]> # indicates if an error occurred.
	<key 'HasResults'><value [boolean]> # indicates if there are results.
	<key 'Configuration'><value [hashtable]> # configuration
		<key [string]><value [hashtable]>
	<key 'ErrorMessages'><value [object[]]> # array of error messages.
}
```
