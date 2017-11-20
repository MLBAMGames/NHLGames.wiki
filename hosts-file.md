## // _Hosts file issues_
NHLGames does not have access to the Hosts file? You will have to add the entry line manually.    

    Disable your anti-virus or other software like malwarebytes will doing these steps
    Hosts file location: `C:\Windows\system32\drivers\etc\`   
*(Also in NHLGames settings using the action "Open Hosts file location" in the drop down list "Hosts file")*

### /// Hosts file is protected and cannot be modified
> You will have to give administrator access to NHLGames, there are two ways:
> - Right-click on NHLGames and select *Run as an administrator* (answer yes if it asks to restart with admin privileges)  
> - Change the permissions (details below)
> 
> Using an administrator account (or might work with a user account), browse to C:\Windows\system32\drivers\etc\ and right-click on `Hosts`, then "Properties" > "Security" > "Edit", select the "users" account or your user account (same as the one that appears when you hit `Windows + L`), then check "Allow, Full control", click on both "OK" to close the opened windows. After that NHLGames should be able to edit your Hosts.   
![image](https://user-images.githubusercontent.com/23088305/32588351-2443f496-c4dc-11e7-97f4-b86e5ea66789.png)   


### /// App can't edit the Hosts file, another process is using it or access is denied

#### Editing the Hosts file with NHLGames:
> Open NHLGames and go in Settings tab and select the "Hosts file" drop down list. There are some hosts file actions in this list that you can activate by clicking *GO*:
> - Select action *Copy to clipboard the authentication bypass line*
> - Select action *View Hosts file content in Notepad* (or *Open Hosts file location* and select Notepad)
> - Paste the line using *CTRL+V* (or right-click > paste)
> - Save the Hosts file **but make sure** the filename is **hosts**, *not hosts.txt*, and the file type is **All Files (\*.\*)**, *not Text Documents (\*.txt)*
> - Test the file by selecting the hosts action in NHLGames *Test if the NHL.tv authentication bypass works*

#### Editing the Hosts file with command lines:  
> Open a terminal or a command line by typing in windows menu:   
> `command prompt`   
> 
> In the command prompt, type the following:    
> `ping powersports.ml`    
> 
> The response should give you the IP address to use for the hosts entry.   
To edit your hosts file, do the following:
> - Press the start button, paste: 
> `notepad C:\Windows\System32\drivers\etc\hosts`
> - Press Ctrl+Shift+Enter (to run it as an administrator)    
> - Add or modify the line that looks like this: `xxx.xxx.xxx.xxx mf.svc.nhl.com`
> - Replace `xxx.xxx.xxx.xxx` by the IP address that you got earlier.
> - Save the Hosts file **but make sure** the filename is **hosts**, *not hosts.txt*, and the file type is **All Files (\*.\*)**, *not Text Documents (\*.txt)*
