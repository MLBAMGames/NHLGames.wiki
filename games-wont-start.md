## // _Games won't start_
### /// Check your Hosts file
> If you clicked on a stream and nothing starts after the loading spinner has disappeared.    
> Go to Settings and select the Hosts Actions: **Test if the NHL.tv authentification bypass works**     
> Click on *Go* to check if your Hosts file has been successfully modified by NHLGames.  
>   
> If it shows *Failure*, you won't be able to see a stream until you fix your [Windows Hosts file](hosts-file-issues).

### /// Open the Task Manager and kill processes
> A process might still be running in the background. You will have to terminate it.    
> Press all together *CTRL+SHIFT+ESC*, your task manager will open.    
> Go to *Processes* and order processes by name, by clicking on *Image Name*.    
> Search these processes, right click on them and select *End Process*:   
> - livestreamer.exe (or) streamlink.exe
> - mpv.exe (or) mpc.exe (or) vlc.exe (depends on which media player you use)

### /// Use the alternate CDN (Content Delivery Network)
> If a specific stream does not work, but others work, you might want to turn on "Use the alternate network". NHLGames will switch from using Akamai to Level 3.

### /// Check your antivirus, windows defender or malware bytes
> If our app is blocked by your firewall or any software protection, it won't be able to get the stream url.    
> Also, if the streamer (livestreamer.exe / streamlink.exe) is blocked or in quarantine it won't be able to stream it to your media player.    
>     
> You might be want to try a different streamer or a different version to see what it's working best for you.
> - [Livestreamer](http://docs.livestreamer.io/install.html)
> - [Streamlink](https://streamlink.github.io/install.html)

### /// Check for running background processes that did not end
> If you press *CTRL+SHIFT+ESC* and go to *Processes* and find a running process named:   
> livestreamer.exe, streamlink.exe, mpv.exe, mpc.exe or vlc.exe.    
> Right click on these and click on *End task*.