## // _Player is lagging_

### /// Select a lower stream quality
> Sometimes lowering the stream quality helps getting a flawless stream. Specially when all games are Live, the servers get hit by all users streaming games at the same time and requesting content. To set a lower quality, go to NHLGames Settings > Stream Quality.

### /// Enable caching in your player
> Go to NHLGames Settings and Enable Players args, then add this line inside the text box.     
> `--cache XXXX`
>    
> Value `XXXX` is a value in KB. It goes from 1024, 2048, 4096 to 8192.

### /// Enable multi-threaded streaming
> Go to NHLGames Settings and Enable **Streamer args**, then add this line inside the text box.    
> `--hls-segment-threads X`     
>    
> Value `X` goes from 1 to 10. A value of 2 or 4 should be enough.

### /// Are you using a laptop on power saver mode ? --> use Performance mode
> Streaming games needs processor time and network bandwidth, so your laptop has to be set to *High Performance* mode.

### /// Try to disable Windows auto tuning level
> Open Command Prompt and type:   
> `netsh int tcp set global autotuninglevel=disabled`    
>     
> If this impacts your connection and you want to return to the default value, type:    
> `netsh int tcp set global autotuninglevel=normal`

### /// Are you using VLC 3.0 ? --> use 2.2.4
> If you run VLC 3.0 and it's stuttering, lagging or not rendering well, go back to the most stable version 2.2.4:
> - [x86 (VLC 2.2.4 32bits exe)](https://download.videolan.org/pub/videolan/vlc/2.2.4/win32/vlc-2.2.4-win32.exe)
> - [x64 (VLC 2.2.4 64bits exe)](https://download.videolan.org/pub/videolan/vlc/2.2.4/win64/vlc-2.2.4-win64.exe)
> - [VLC 2.2.4 path](https://download.videolan.org/pub/videolan/vlc/2.2.4/)