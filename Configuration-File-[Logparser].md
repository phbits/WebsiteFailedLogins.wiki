A full installation of Logparser is unnecessary but will still work. At a minimum, WebsiteFailedLogins only needs access to a folder containing the latest version (v2.2.10) of `logparser.exe` & `logparser.dll`. Place each of these files into a folder where the user has Read & Exec access.

The example value (below) has a configuration `Path = D:\Tools\`. This would mean each logparser file would have a fullpath value of:
 * `D:\Tools\Logparser.exe`
 * `D:\Tools\Logparser.dll`

### Download ###
https://www.microsoft.com/en-us/download/details.aspx?id=24659

### Example Value ###
```ini
Path = D:\Tools\
```