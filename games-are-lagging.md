## // _Games are lagging_

### /// Select a lower stream quality
> Sometimes lowering the stream quality helps getting a flawless stream. Specially when all games are Live, the servers get hit by all users streaming games at the same time and requesting content. To set a lower quality, go to NHLGames Settings > Stream Quality.

### /// Start games behind live streams
> Go to NHLGames Settings, select VLC as your player and Enable Streamer args, then add this line inside the text box.   
> `--hls-live-edge=XXXX` 
>
> Value `XXXX` is a value in minutes at times 12.   
> Example, game started at 7pm, its 8pm now, so 60 x 12 = 720   
> *Tip: Turn the output on and just play the file in VLC as it's downloading so you can skip through commercials*   
> Credit to: [phantic17](http://www.reddit.com/u/phantic17)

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
> Streaming games needs processor time and network bandwidth, so your laptop has to be set to *High Performance* mode. You should have a quick access to this setting next to the clock in the task bar, click on Power Options (battery logo) and drag the track bar to Best Performance.

### /// Try to disable Windows auto tuning level
> Open Command Prompt and type:   
> `netsh int tcp set global autotuninglevel=disabled`    
>     
> If this impacts your connection and you want to return to the default value, type:    
> `netsh int tcp set global autotuninglevel=normal`