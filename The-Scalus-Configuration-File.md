# Protocol List        
```json    
Protocols": [   
    {   
        "Protocol": "myprotocol",   
        "AppId": "applicationId"   
    }    
  ]  
 ````     

|Name|Description|Required|
|---|---|---|
|Protocol|The name of the protocol|Y|
|AppId|The Id of a configured application to handle this protocol. Only 1 application can be assigned to a protocol.||


# Application List   
```json      
"Applications": [
    {
      "Id": "applicationId",
      "Name": "applicationName",
      "Description": "optional description",
      "Platforms": [  "Windows", "Linux",  "Mac" ],
      "Protocol": "myprotocol",
      "Parser": {
        "ParserId": "url",
        "Options": [
          "waitforexit"
        ],
        "UseDefaultTemplate": false,
        "UseTemplateFile": "/path/tofile",
        "PostProcessingExec": "path/toplugin",
        "PostProcessingArgs": [ "arg1", "arg2" ]
      },
      "Exec": "/path/tocommand",
      "Args": [ "arg1", "arg2 " ]
    }
  ]
}
```` 

|PropertyName|Description|Required|Can Contain Tokens|
|---|---|---|---|
|Id|A unique id for the application.|Y|	|
|Name|A user-friendly name for the application: this is the name displayed on the UI. |Y||
|Description|A description for the application.|||		
|Platforms|The list of platforms supported for this application. When assigning an application to a protocol, the UI will only display the list of applications that are supported by the current platform. Valid values are: _**[ Windows, Linux, Mac ]**_|Y||	
|Protocol|The protocol supported by the application|Y||	
|ParserId|The predefined parser that will be used to parse the URL. Valid values are: _**[ rdp, ssh, telnet, url ]**_ . The default _**url**_ parser can be used to parse any standard URL|Y||	
|Options|A list that identifies how scalus handles the running application. Currently, the only supported option is the wait option, which determines how scalus waits for the running application. Valid values are _**[ waitforinputidle, waitforexit, wait ]**_. The _**wait**_ option waits for default 20 secs, but can be configured, e.g. _**wait:60**_ (wait for 60 seconds)|||	
|UseDefaultTemplate|Supported by the rdp parser only. A default template is generated suitable for use by Microsoft Remote Desktop.  This template is copied to a temporary file that can be identified using the _**%GeneratedFile%**_ token. The default values in this file can be overwritten in a URL by passing the corresponding setting in the RDP url,  e.g. the default value for _**selectedmonitors**_:  can be overridden in the URL: _**rdp://full+address=s:myhost&username=s:myuser&selectedmonitors:s:one**_.|||	
|UseTemplateFile|The full path to a (text) template file to use for the application. The template will be copied to a temporary file, replacing any scalus tokens found in the file. Only the values in this template will be included in the generated file, which can be identified  using the _**%GeneratedFile%**_ token.  If the template is a Microsoft Remote Desktop file, then rdp settings in the template can be overridden in the URL only if the template file contains an empty value for the property e.g. if the template contains the value _**selectedmonitors:s:**_  then the _**selectedmonitors**_ property can be overridden in the URL  _**rdp://full+address=s:myhost&username=s:myuser&selectedmonitors:s:one**_.||Y|
|PostProcessingExec|The full path to an executable file that will be run to process the _**%GeneratedFile%**_ before launching the application. This can be used to customize the default template. This program must not prompt for input.||Y|
|PostProcessingArgs|The arguments to pass to the _**PostProcessingExec**_ executable.||Y|
|Exec|The full path to the application to run, e.g. _**"Exec" : "%AppData%/MyDir/Myprogram.exe"**_. |Y|Y|
|Args|The list of arguments to pass to the application, e.g. _**"Args": [ "-u", "%User%", "-f", "%GeneratedFile%", "-h", "%HOST%" ]**_ ||Y|

   
