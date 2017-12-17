## // _App won't start_

### /// Red message box about No Internet Access/No Config file and app closes
> - Check if you have access to Internet.
> - Make sure that it can ping our domain. Open command tool (cmd.exe) and type `ping OUR.SERVER.DOMAIN`. You can get one of our domain by opening NHLGames.exe.Config with Notepad add find the `ServerList` line, every domain is separated by `;`. Set manually the domain that works for you by changing the `value` of the `SelectedServer` line.
> - Make sure that Windows Defender, your antivirus, your firewall or any other protection tool did not blocked NHLGames or removed app files from NHLGames folder (like NHLGames.exe.Config file)

### /// Application error --> Download Microsoft .NET Framework 4.5
> If you get an error that says ***Failed to initialize NHLGames.exe*** when trying to open NHLGames. That means you have to:
> - Download and install [Microsoft .NET Framework 4.5](https://www.microsoft.com/en-ca/download/details.aspx?id=30653) or up
> - Run an Windows Operating System older than Windows Vista: 7, 8, 10.

### /// Windows protected your PC --> Run anyway
> If you get an error on Windows 10 that says ***Windows Smartscreen protected your PC*** when trying to open NHLGames. That means Windows 10 is worried about NHLGames not being an official publisher on Windows Store. Click on *More Infos* and click on *Run anyway*.

### /// Blue message boxes about Hosts file --> See Hosts file section
> If you keep getting blue message boxes about trying to add an entry to your Hosts file and it fails, read more about Hosts file issues in this [section](hosts-file)