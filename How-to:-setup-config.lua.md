# PlayerStats Config.lua

The config.lua is needed to setup your language and functions.
It's like the setup wizard, but just for FiveM resources.

## The Config

### This setup is for your language. 
available at the moment are english and german (`'en' = english, 'de' = german`)
>`Config.lang = 'de'`

### This setup is to stop people that has cracked GTA and wants to play on your server.
My idea to it is just to not allow "crackers". GTA is something that was made with *LOVE* and I do not want anyone who does not appreciate the work for GTA on **my** server. This means that you can set this to false and ***allow*** people that has cracked GTA.
> `Config.noPirates = true`

### This setup does set up the position of where the debug menu appears
available setups are: `left-top`, `right-top`, `center-top`
> Config.Mpos = 'left-top'

### This setup have to be ***true*** to disable it!
it sends a chatmessage to every user to remember you, to update playerstats.
> Config.noglobalupdatemsg = false

### This setup does display the current location in the debug menu
If you have no idea what this does: example(location: strawberry)
> Config.Zones = false

### Does kick players that are banned on rockstar or social club
The most players that get's banned on GTA online, does have a modding menu, so this should just kick them to go sure that they can't hack on your server and doing stuff like money rains and more. 
(Those players can get reported to FiveM if a menu is not allowed on your server)
> Config.NoHacks = true

[next site](https://github.com/Real-RP/playerstats/wiki/how-to:-Use-a-outdated-version)
