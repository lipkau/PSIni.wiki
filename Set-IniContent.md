# Table of Contents
* [Description](#description)
* [Usage](#usage)
  + [Parameters](#parameters)
	- [FilePath](#filePath)
	- [InputObject](#inputObject)
  	- [NameValuePairs](#nameValuePairs)
	- [Sections](#sections)
+ [Alias](#alias)
  + [Examples](#examples)
    - [Example 1: Update multiple values in the same section](#example-1)
    - [Example 2: Update similar keys in different sections](#example-2)
    - [Example 3: Modify ini input that is passed in](#example-3)
    - [Example 4: Modify the value of a sectionless key](#example-4)

# Description
This function updates specified keys to new values in all sections or certain sections of an ini file. It can be used to either add new values or change existing ones. To comment, uncomment, or remove keys use those related functions instead.

The ini source can be specified by a file or piped in by the result of Get-IniContent. 

The modified content is returned as a ordered dictionary hashtable and can be saved to a file using Out-IniFile.

# Usage
## Parameters
### FilePath
This parameter specifies the path to the input file. 
**Type:** String
_This parameter must be provided if an InputObject is not piped in. The value cannot be empty or null. Parameter position is 0._

### InputObject
This parameter specifies the object to be written to the file. Enter a variable that contains the objects or type a command or expression that gets the objects.
**Type:** System.Collections.IDictionary

_This parameter must be provided if FilePath is not used. The value cannot be empty or null and can be provided over the pipeline._

### NameValuePairs
This parameter specifies a Hashtable of one or more key names and values to modify. If they don't exist, they will be added.
**Type:** HashTable
_This parameter must be provided._

### Sections
This parameter specifies a string array of one or more sections to limit the changes to, separated by a comma.

Surrounding section names with square brackets is not necessary but is supported.

Ini keys that do not have a defined section can be modified by specifying '_' (underscore) for the section.
**Type:** String Array

## Alias
By default the Module provides an alias `sic` for the function.

## Examples

### Example 1
Sample INI file:
```INI
[Printers]
Port=3023
Type=USB
Name With Space=SomeValue
```
Read in the INI file c:\myinifile.ini, add or update the 'Name With Space' and 'AnotherName' keys in the [Printers] section to the values specified, and save the modified ini to $ini.

```PowerShell
$ini = Set-IniContent -FilePath "C:\myinifile.ini" -Sections 'Printers' -NameValuePairs @{'Name With Space' = 'Value1' ; 'AnotherName' = 'Value2'}
```
Sample INI content of $ini["Printers"] **after** changes. Note that this has not yet been saved to a file.
```PowerShell
>     Name                   Value                                                  
>     ----                   -----                                                  
>     Port                   3023                                        
>     Type                   USB
>     Name With Space        Value1
>     AnotherName            Value2
```

### Example 2
Sample INI file **before** changes:
```INI
[Terminals]
Front=Reg1
DriveThru=Reg2
Updated=1/1/2017
[Monitors]
Kitchen=1
Fryer=2
Alternate=3
Updated=11/25/2016
```

Read in the INI file c:\myinifile.ini and add or update the 'Updated' key in the [Terminals] and [Monitors] sections to the value specified.
        The ini is then piped to Out-IniFile to write the INI file to c:\myinifile.ini. If the file is already present it will be overwritten.

```PowerShell
Set-IniContent -FilePath "C:\myinifile.ini" -Sections 'Terminals','Monitors' -NameValuePairs @{'Updated=FY17Q2'} | Out-IniFile "C:\myinifile.ini" -Force
```

Sample INI file **after** changes:
```INI
[Terminals]
Front=Reg1
DriveThru=Reg2
Updated=FY17Q2
[Monitors]
Kitchen=1
Fryer=2
Alternate=3
Updated=FY17Q2
```

### Example 3
Sample INI file **before** changes:
```INI
[Printers]
Port=3023
Header=Welcome to Test Company Store #<StoreNum>
Footer=(c)2017 My Test Company Inc
Type=USB
[Scanners]
Port=1585
Header=Store #<StoreNum>
Footer=(c)2017 My Test Company Inc
Type=Serial
```
Read in the INI file c:\myinifile.ini using Get-IniContent, then pipe it to Set-IniContent to add or update the 'Header'  and 'Update' keys in all sections
        to the specified values. The ini is then piped to Out-IniFile to write the INI file to c:\myinifile.ini. If the file is already present it will be overwritten.

```PowerShell
Get-IniContent "C:\myinifile.ini" | Set-IniContent -NameValuePairs @{'Header' = 'True' ; 'Update' = 'False'} | Out-IniFile "C:\myinifile.ini" -Force
```

Sample INI file **after** changes:
```INI
[Printers]
Port=3023
Header=True
Footer=(c)2017 My Test Company Inc
Type=USB
Update=False
[Scanners]
Port=1585
Header=True
Footer=(c)2017 My Test Company Inc
Type=Serial
Update=False
```

### Example 4
Sample INI file **before** changes:
```INI
Updated=6/23/2009
[Terminals]
Front=Reg1
DriveThru=Reg2
Updated=1/1/2017
[Monitors]
Kitchen=1
Fryer=2
Alternate=3
Updated=11/25/2016
```
Read in the INI file c:\myinifile.ini using Get-IniContent, then pipe it to Set-IniContent to add or update the [Updated] key that is orphaned, i.e. not specifically in a section. The ini is then piped to Out-IniFile to write the INI file to c:\myinifile.ini.

```PowerShell
Get-IniContent "C:\myinifile.ini" | Set-IniContent -NameValuePairs @{'Updated'='FY17Q2'} -Sections '_' | Out-IniFile "C:\myinifile.ini" -Force
```

Sample INI file **after** changes:
```INI
Updated=FY17Q2
[Terminals]
Front=Reg1
DriveThru=Reg2
Updated=1/1/2017
[Monitors]
Kitchen=1
Fryer=2
Alternate=3
Updated=11/25/2016
```
