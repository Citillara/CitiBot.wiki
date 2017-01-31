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
* `!join` Makes the bot join immediately a channel. Can only be issued by developpers and above
* `!part` Makes the bot leave immediately a channel. Can be issued by broadcaster and above

