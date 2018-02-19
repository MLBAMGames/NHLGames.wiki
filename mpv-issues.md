## // _MPV issues_

### /// _MPV no video, just audio --> Update needed_
> MPV team decided to use your GPU for better performance, normally media player don't use your graphic card that much, but MPV newest version does and so you need to update your graphic card driver. At first, try to run these files that we added to NHLGames, run these as an administrator (right click and select this option):   
> - *mpv\updater.bat*    
> - *mpv\installer\updater.ps1* 
> - *mpv\installer\mpv-install.bat*     
> - *mpv\installer\configure-opengl-hq.bat*    
>
> Or, install the latest version of your graphics drivers. It's best if you get the drivers from your GPU vendor rather than using the ones from Windows Update. You can also switch from MPV to VLC or MPC-HC if it still does not work.

### /// _Error 216 (player failed to start) / 193 (not a valid Win32 app) --> Wrong mpv version_
> NHLGames comes with the common version of MPV, the 64 bits version. If you get the error 216, it means that your computer is a 32 bits system and you will have to download MPV 32 bits. Download it and extract the mpv folder somewhere that you will remember because you will have to set the same path to the .exe file every time you update NHLGames. Set the MPV path in Settings.    
> 
> MPV 32 bits version: [mpv-i686-20171216-git-e1ac0c1.zip](https://github.com/NHLGames/NHLGames/files/1645103/mpv-i686-20171216-git-e1ac0c1.zip)

### /// _MPV all controls_
> You can find this same picture and the documentation (pdf) in NHLGames folder: `/NHLGames/mpv/doc/`
>
>[![image](https://user-images.githubusercontent.com/23088305/34462382-b0200ce0-ee10-11e7-8c41-963d4a311e7d.png)](https://user-images.githubusercontent.com/23088305/34462382-b0200ce0-ee10-11e7-8c41-963d4a311e7d.png)
> 
> _Quick view on the bindings_   
> Volume down: `9`   
> Volume up: `0`   
> Pause: `space / right-click`    
> Fullscreen: `f / double-click`
