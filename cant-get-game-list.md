## // _Can't get game list_

### /// _Blue spinner doesn't stop_
> The app sends many web requests at the same time to get games list faster. Some slower computers are loosing tracks of these requests after too many refreshes.So, if the spinner keeps spinning for more than 10 seconds, try refreshing or just restart the app.

### /// _Red message box error about Getting streams/games in manager failed_
> Your computer or the app lost track of some web requests, so you will have to restart the app.

### /// _Failed to fetch game schedule, server X seems down --> Check your internet adapter_
> There are many reasons for this issue `Server http://statsapi.web.nhl.com/api/v1/schedule seems down`, one of these is your computer may loose Internet connection after leaving sleep mode. Here are the steps to prevent the network adapter to sleep:
>- windows start menu
>- search for : Power & Sleep Settings
>- at the title "Related settings" click on "Additional power settings"
>- on the plan selected, click on "Change plan settings"
>- click on "Change advanced power settings"
>- Wireless Adapter Settings > Power Saving Mode
>- remember the previous value then change it for Maximum Performance
>
> --------------
>
>- windows start menu
>- search for : Device Manager
>- expand Network adapters
>- select your main network adapter, it should be the one starting with a company name, like Realtek (Not "WAN" adapter)
>- right click on it, select Properties
>- select the Power Management tab
>- remember the previous value then uncheck "Allow the computer to turn off this device to save power"