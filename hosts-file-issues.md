## // _Hosts file issues_
### /// App can't edit the Hosts file or another process is holding it ---> Add the entry line manually
> Open a terminal or a command line and type the following:    
`ping powersports.ml`    
> 
> The response should give you the IP address to use for the hosts entry.   
To edit your hosts file, do the following:
> - Open Notepad as Administrator (right-click -> Run as Administrator)     
> - Browse to C:\Windows\system32\drivers\etc\ and open "hosts"
> - Add or modify the line that looks like this:   
`xxx.xxx.xxx.xxx mf.svc.nhl.com`
> - Replace `xxx.xxx.xxx.xxx` by the IP address that you got by using ping command above.
> 
> (source: [StevensNJD4](https://github.com/StevensNJD4))

### /// Windows can't find Hosts file or access is denied --> Add the entry line manually
> NHLGames can't have access to the Hosts file? You will have to add the entry line and paste it to your Hosts file located in C:\Windows\System32\Drivers\etc\. You can do it by using the Hosts file actions in the Settings tab in NHLGames and click on *GO*:
> - Select action *Copy to clipboard the authentication bypass line*
> - Select action *View Hosts file content in Notepad* or *Open Hosts file location* and select Notepad
> - Paste the line *CTRL+V*
> - Save the Hosts file and make sure the filename is **hosts**, *not hosts.txt*, and the file type is **All Files (\*.\*)**, *not Text Documents (\*.txt)*
> - Test the file by selecting the hosts action in NHLGames *Test if the NHL.tv authentication bypass works*
