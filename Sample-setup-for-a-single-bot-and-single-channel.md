# I. Database

1) Install / Setup a MySQL/MariaDB database
2) Create a new database and import all the tables from
https://github.com/Citillara/CitiBot/blob/master/database_creation_scripts/tables.sql
3) Get an OAuth token for your bot here https://twitchapps.com/tmi/
4) Edit and run the following inserts into your database

Replace "BotUsername" with the username you used for getting the OAuth token
Replace "oauth:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" with the OAuth token you got
Replace "#initialchannel" with the channel you want the bot to join at startup. Channels on twitch are usernames with '#' at the beginning

`INSERT INTO t_bots (Id, Name, Password, Enabled) VALUES`
`(1, 'BotUsername', 'oauth:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa', 1);`

`INSERT INTO t_bots_channels (Id, Channel, Greetings, BotId, AutoJoin) VALUES`
`(1, '#initialchannel', 0, 1, 1);`

`INSERT INTO t_bots_plugins (Id, PluginName, BotId) VALUES`
`(1, 'CookieGiver', 1),`
`(2, 'GenericCommands', 1);`

# II. Bot

1) Open visual studio (2012 or superior)
2) Create or open a solution (you can create a solution with an empty project)
3) Download and add the 3 following projects to the solution
https://github.com/Citillara/IrcClient
https://github.com/Citillara/TwitchClient
https://github.com/Citillara/CitiBot
4) Make sure that TwitchClient gets the correct reference to IrcClient and CitiBot to TwitchClient and IrcClient
5) Edit the app.config file of the CitiBot project and put your own database connection information
6) Compile and run