# Admin Commands
## General Commands
* `/alca` - Display Alcatraz plugin version
* `/alca reload` - Reload Alcatraz settings from config.ml
* `/alca update` - Check Alcatraz update status
* `/alca here` - Prison setup current location selector
* `/alca setup [prisonName]` - Begin setup process for supplied prison name
* `/alca delete [prisonName]` - Delete supplied prison
* `/alca prisons` - List all prisons
* `/alca prison [prisonName] cells` - List all cells within supplied prison
* `/alca add [prisonName] chest [food/random/reward]` - Enters sign setup selection for supplied prison
* `/alca add [prisonName] cell [cellNumber]` - Adds cell number to supplied prison
* `/alca add [prisonName] sign cell [cellNumber]` - Enters sign setup selection for supplied cell number in supplied prison
* `/alca force [playerName] [prisonName]` - Force player to serve time within supplied prison, like the classic jail command

## Override Commands
* `/alca set [playerName] [kills/timein/timeleft/strikes/money] [value]` - Updates supplied statistic for supplied player
* `/alca kick [prisonName] [playerName]` - Kicks player from supplied prison

# User Commands
## General
* `/alc` - Alcatraz information
* `/alc play` - View available Alcatraz prisons to play
* `/alc play [prisonName]` - Play Alcatraz in supplied prison
* `/alc quit` - Quit playing Alcatraz
* `/alc spawn` - Return to prison spawn

## In Game Commands
* `/alc cost` - View cost sheet of items inmates can purchase
* `/alc buy [minute/strike] [#]` - Buy specified number of items
* `/alc buy list` - View list of items inmates can purchase