# Commands

## General remarks

The bot does have a level hierarchy for users when determining commands usage. 
If a command does not specify who can use it, then it's available for everybody.

From top to bottom : 
1. Citillara : lead dev
2. Developper : bot devs
3. Admin : Twitch admins
4. Broadcaster : current channel broadcaster
5. Global moderator : Twitch global moderators
6. Staff : Twitch staff
7. Moderator : current channel moderators
8. Subscriber : current channel subscribers
9. All others

## Generic commands
* `!join <channel>` Makes the bot join immediately a channel. Can only be issued by developpers and above
* `!part <channel>` Makes the bot leave immediately a channel. Can be issued by broadcaster and above
* `!pyramid <text>` Makes a chat pyramid of the text immediately following. Citillara only
* `!raid <channel>` Bot will spam the raid message set by the !raidmessage command and the computed url of the channel in the current channel. Broadcaster and above
* `!raidmessage <text>` Sets the raid message that will be spammed by the !raid command. Broadcaster and above
* `!roll <number>` Bot will roll a positive integer between 1 and <number>. Aliases : `d2`, `d4`, `d6`, `d8`, `d10`, `d12`, `d20`, `d100`
* `!timediff` Computes the time difference between 2 times. Example : `!timediff 1:30:50 0:55:12`
* `!uptime` Tells the current bot uptime since last reboot
* `!version` Tells current bot versions of core and libraries
