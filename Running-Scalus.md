* Scalus provides a UI to view and edit the configuration file, and a command line utility to aid testing and troubleshooting.    
* To view and edit the current scalus configuration, run the following command to start the UI:    
**_scalus ui_**
* The location of the scalus files is platform-dependent. To view the location on your platform, click on Help from the SCALUS UI, or run _**scalus info**_ from the command line.
* Scalus edits a user's personal copy of the scalus.json file. If the configuration file doesn’t already exist, then a new working copy will be copied from the installed example. To reset your personal copy of the scalus.json file to the installed default at any time, delete it from %AppData%/scalus.
* To test the current scalus configuration for a URL, run the following command to launch the application configured for the URL: 
_**scalus launch –u url**_  
* A protocol can be registered from the UI or from the scalus command line utility.  The command _**scalus info**_ displays the currently configured protocols and reports whether they are registered with the OS.



