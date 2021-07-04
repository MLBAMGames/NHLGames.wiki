NHLGames doesn't support casting, but here are some ways to do it. Follow these steps if you want to play the game on your TV.

> If you stream a live game and it lags, use the [Rewind feature](https://github.com/NHLGames/NHLGames#rewind-and-replay) to set your stream _X_ minutes behind Live and get a nice buffer.

## _Using VLC and your phone to cast_

<img align="right" src="https://user-images.githubusercontent.com/23088305/124397933-0be15080-dce1-11eb-97ab-9ec7b81c3275.gif" />

You can host the stream on your PC by using VLC player output to let any other devices connect to it from your local network, _having a pool party maybe? want your chromecast to stream it?_     
If you open external port on your router you may also stream it over the Internet, _having to wait 2hrs at the hospital?_
    
Open NHLGames, go to Settings, 
- Select _VLC_ as your default player
- Enable Player args and type `--sout=#http{mux=ts,dst=:8080/stream}`  
- Click on a stream, VLC should open after accepting new configs to your firewall.  
- Visit [localhost:8080/stream](http://localhost:8080/stream), it should open a stream popup if you set it right, if it does you can move to the next steps. Otherwise, you may need to open the port on your firewall and your router

Go on your phone and download/use a player such as _VLC_ or _MPV_ to open the link `YOUR_IP:8080/stream` replace `YOUR_IP` by your internal (easier and only works at home) or external IP (public access for anyone). Use this [online doc to find your public or local IP](https://www.avast.com/c-how-to-find-ip-address) or follow the checklist below:

- To get your internal IP (local/home/LAN): 
   - Click on the Network icon in the taskbar
   - Select the network you are connected on
   - It opens the network page, click on the network name again, the first button under `Ethernet` title.
   - Scroll down to Properties: IPv4 address
   - Use the IPv4 address to connect with your phone to the stream, like shown here, on the right
   - You may need to open your port `8080` on your PC firewall to let other local devices connect to your PC.
- To find your external IP (internet/public/WAN):
   - [google `my ip`](http://google.com/search?q=my+ip)
   - Open your port `8080` on your PC  firewall to let your router connect other devices from internet or local to your PC
   - Forward the same port on your router from Internet to your PC IP:PORT, google `YOUR_ROUTER_MODEL port forwarding` 
   - _Warning: By using your external IP, you let anyone connect to your home network so be careful._

![image](https://user-images.githubusercontent.com/23088305/124363564-f2210a00-dc09-11eb-9ba1-8ef03be952c6.png)
![network](https://user-images.githubusercontent.com/23088305/124395323-7b4f4400-dcd1-11eb-894d-237e63f8aef4.gif)

## _Using VLC to cast_

![image](https://user-images.githubusercontent.com/23088305/37436787-15ef5fe2-27c0-11e8-8a47-b0a25b40a598.png)

## _Using Google Chrome to cast_

![image](https://cloud.githubusercontent.com/assets/23088305/25557771/3570cf2a-2ce6-11e7-980a-b605b93c66dc.png)

3. Select a pc monitor you want to share. Make sure audio share is checked.

<img src="https://cloud.githubusercontent.com/assets/23088305/25556591/3145542a-2ccd-11e7-8ba4-d4947e2bb84f.png" width="460"/>

4. Use NHLGames to get a stream, once the game plays, move the media player window to the right monitor and enjoy the show.

<img src="https://cloud.githubusercontent.com/assets/23088305/25556617/a6caab1e-2ccd-11e7-89d3-c9177a997ed1.png" width="300"/>