## // _Games won't record_
### /// Recorded files are around 10 seconds long or less
> If you can't get the Ouput option to work, you are probably a Windows 7 user (some reported that the output option only works on Windows 10). You might want to try to use an older version of your streamer (livestreamer or streamlink). If it still does not work:
> Select VLC as the default player   
> Enable the Streamer args in settings    
> Add: `--sout file/ts:FILENAME.mp4`. It will record the game using VLC player.
>     
> - [Livestreamer](http://docs.livestreamer.io/install.html)
> - [Streamlink](https://streamlink.github.io/install.html)