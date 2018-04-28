## // _How to avoid being spoiled by how long the archived game lasts using MPV player_
Tired of watching archived games and getting clues as to how long the game lasts, thereby indicating whether the game goes into overtime or not.


In your NHLGames settings, scroll down to "Player Args" and enter this:    
`--osd-level=0 --script-opts=osc-layout=slimbox,osc-valign=-1.11,osc-halign=2.7,osc-deadzonesi`

### Here's what this does:    
- `--osd-level=0` : disables the On Screen Display ( the box that pops up every time you seek and shows how far into the file you are).
- `--script-opts` : customize the On Screen Control with custom commands that follow (`osc-layout`).
- `osc-layout=slimbox`: sets the OSC layout to a much smaller and cleaner design.
- `osc-valign=1.11` : pushes the entire OSC all the way to the top, and then some, to completely hide the seek bar.
- `osc-halign=2.7` : pushes the OSC again, this time way to the right, hiding the Remaining Time display and the Cache display.
  > You can tweak this number if you want to see the cache time.
- `osc-deadzonesize=0.95` : shows the OSC when the mouse is on the top 5% of the video window

Don't forget to turn it off when watching live games.

Credit: [/u/PistachioPlz](http://www.reddit.com/u/PistachioPlz)