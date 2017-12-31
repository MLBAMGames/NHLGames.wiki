# NHLGames Wiki 

# Documentation
<a href="https://github.com/NHLGames/NHLGames/blob/master/README.md"><img src="https://user-images.githubusercontent.com/23088305/32590260-82591b5a-c4e7-11e7-9190-2a344776cc66.png" width=150 align="right"/></a>
Tool to watch NHL games in High Definition
> Choose a date by using the calendar or the nav arrows.  
Choose a game that you want to watch.   
Click on a stream link inside the game panel.   
Enjoy the game.   

If you want to know more about NHLGames or see a quick overview :  
[Read the documentation](https://github.com/NHLGames/NHLGames/blob/master/README.md)

# Requirements
#1 - A Media Player   
[MPV](https://mpv.io/installation/) : a free, open source, and cross-platform media player (*added to NHLGames*)   
[VLC](https://www.videolan.org/vlc/index.html) : a free and open source cross-platform multimedia player  
[MPC](https://mpc-hc.org/downloads/) : an extremely light-weight, open source media player   

#2 - A Streamer    
[LiveStreamer](http://docs.livestreamer.io/install.html) : a command-line utility that extracts streams from the web and pipes them into a media player (*added to NHLGames*)    
[StreamLink](https://streamlink.github.io/install.html) : the same based command-line utility with many more plugins

# Support

## NHLGames
User Interface only. All external apps that NHLGames use to get streams can affect NHLGames and it can become buggy. Every category below are all kind of external applications that can affect the way NHLGames works.
* [App won't start](app-wont-start)
* [App can't edit Hosts file](hosts-file)
* [Games won't record](games-wont-record)
* [Settings won't save](settings-wont-save)

## Getting streams
### NHL API
We also use the official NHL API server to get infos about games and to find streams, so if NHL updates their API, it can also affect NHLGames.

### Server & Hosts file
We use a server to decode NHL streams to let you access their streams and sometimes our server has its own issues that can affect NHLGames. To give you access to NHL, this server has to be identify by your PC has the official NHL server. To fake it, NHLGames use the Windows Hosts file and if your computer does not let NHLGames write an entry line to it, you won't be able to stream games.

  * [Can't get game list](cant-get-game-list)
  * [Games without streams](games-without-streams)
  * [Testing Hosts file fails](hosts-file)

## Watching streams
### Streamer
Having a media player set is not enough! To stream games we use a streamer to send data to your media player, this streamer is a free open source external app that we add to the archive but do not support. The one we provide with NHLGames is [LiveStreamer](http://docs.livestreamer.io/), we also suppport [StreamLink](https://streamlink.github.io/). Make sure that you have a streamer path set in Settings.
  * [Games won't start](games-wont-start)
  * [Streaming wrong game](streaming-wrong-game)

### Media players
If you have issues with one player you can try another player at any time by choosing another player in the Settings tab in the app under the Players section. Just make sure your choosen player is installed and the path is set in the settings tab. No need to download MPV, it comes with NHLGames and should work.
  * [No playback](no-playback)
  * [Games are lagging](games-are-lagging)
  * [MPC no audio](mpc-no-audio)
  * [MPV all controls](mpv-all-controls)