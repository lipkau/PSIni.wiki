# Table of Contents
* [Description](#description)
* [Usage](#usage)
  + [Parameters](#parameters)
    - [Append](#append)
	- [Encoding](#encoding)
	- [FilePath](#filePath)
	- [Force](#force)
	- [InputObject](#inputObject)
  	- [Passthru](#passthru)
	- [Loose](#loose)
+ [Alias](#alias)
  + [Examples](#examples)
    - [Example 1: Save to a file](#example-1)
    - [Example 2: Save to a file and overwrite if it exists](#example-2)
    - [Example 3: Save to a file and also to a variable](#example-3)
    - [Example 4: Create ini content then save it to a file](#example-4)

# Description
This function writes ini content to a file. There are several options provided to control the output.

# Usage
## Parameters
### Append
This parameter adds the output to the end of an existing file, instead of replacing the file contents.
**Type:** Switch

### Encoding
This parameter specifies which file encoding to use when writing out the file. Available options are Unicode, UTF7, UTF8, ASCII, BigEndianUnicode, Byte, or String
**Type:** String
**Default Value:** UTF8

### FilePath
This parameter describes the path of the file to be written.
**Type:** String

_This parameter must be provided. The value cannot be empty or null._
_The path is tested with_ `Test-Path $_ -IsValid`
 
This parameter can be provided over the pipeline.

### Force
This parameter allows the cmdlet to overwrite an existing read-only file.
_Even using the Force parameter, the cmdlet cannot override security restrictions._
**Type:** Switch

### InputObject
This parameter specifies the object to be written to the file. Enter a variable that contains the objects or type a command or expression that gets the objects.
**Type:** System.Collections.IDictionary

_This parameter must be provided._ The value cannot be empty or null and can be provided over the pipeline.

### Passthru
This parameter passes an object representing the location to the pipeline. By default, this cmdlet does not generate any output.
**Type:** Switch

### Loose
This parameter adds spaces around the equal sign, so `key = value` is written instead of `key=value`.
**Type:** Switch

## Alias
By default the Module provides an alias `oif` for the function.

## Examples

### Example 1
Save the content of the $IniVar Hashtable to the INI file C:\myinifile.ini

```PowerShell
Out-IniFile $IniVar "C:\myinifile.ini"
```

### Example 2
Save the content of the $IniVar Hashtable to the INI file C:\myinifile.ini and overwrite the file if it is already present

```PowerShell
    $IniVar | Out-IniFile "C:\myinifile.ini" -Force
```

### Example 3<!-- For some reason I had to escape the $ in this example to make it display correctly -->
Save the content of the \$IniVar Hashtable to the INI file C:\myinifile.ini and also save the file into $file

```PowerShell
    $file = Out-IniFile $IniVar "C:\myinifile.ini" -PassThru
```

### Example 4
Create a custom Hashtable and save it to C:\MyNewFile.ini

```PowerShell
    $Category1 = @{“Key1”=”Value1”;”Key2”=”Value2”}
    
    $Category2 = @{“Key1”=”Value1”;”Key2”=”Value2”}
    
    $NewINIContent = @{“Category1”=$Category1;”Category2”=$Category2}
    
    Out-IniFile -InputObject $NewINIContent -FilePath "C:\MyNewFile.ini"
```
**C:\MyNewFile.ini contents:**
>       [Category1]  
>       Key1=Value1
>       Key2=Value2
>       
>       [Category2]  
>       Key1=Value1
>       Key2=Value2
