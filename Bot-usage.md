## Commands
A dry list of all currently available commands (might be outdated if I forget to edit this page): \
`/admins` - Allows you to add people as bot admins on your server, which will allow them to change the bot's configuration \
`/moderators` - Same as /admins, but moderators can only perform actions such as warning users \
`/debug` - Simple debug command, prints a few IDs \
`/ping` - Pong! \
`/prefix` - Allows bot admins to change the bot prefix on the server \
`/settings` - Currently resets the configuration, will do something actually useful soon:tm: \
`/test` - Why am I even including this \
`/warn` - Allows moderators to create a warning for a user. Warnings are permanently stored, until manually deleted. \
`/warns` - `/warns` shows a list of users with the most warnings. `/warns @user` shows all warnings for a user. `/warns @user csv` also sends a .csv file with all infractions. `/warns rm [ID]` deletes an infraction. \
`/whitelist` - Whitelisted users will be able to bypass antispam rules. \
`/purge` - Mass delete messages
* `/purge 50` just deletes 50 messages
* `/purge 50 @user` selects the last 50 messages, and deletes all that are from @user
* you can also chain multiple users together, for example `/purge 50 @insert,@infi,@jan` (comma seperated, no spaces)
* `/purge 01FJPNHV5AXQW5SAQ11N0WJX0M` just deletes the message with ID `01FJPNHV5AXQW5SAQ11N0WJX0M`, idk why i even added that
* `/purge 01FJPNHV5AXQW5SAQ11N0WJX0M-01FJPQKZ9CTRJ7XAA901GHYPZK` deletes all messages between those 2 IDs (can also be filtered by user like demonstrated above)
* bulk deletes are limited to 100 messages

`/kick` - Kicks a member from the server with an optional reason. \
`/ban` - Bans a member with an optional reason. Syntax: `/ban @user [duration?] [reason?]`
* If `[duration?]` is provided, the user will automatically be unbanned after that time period. It is provided in a format like this: `1h15m30s`. If the input doesn't match that syntax, the `duration` field will simply be skipped and will default to a permanent ban.
* `[reason?]` is an optional ban reason.

`/unban` - Unbans a user from the server, and cancels a temp ban if one is currently in place. Syntax: `/unban [username or ID]`.

## Antispam
The bot has a configurable antispam system. Currently "configurable" means that rules have to be manually created by directly accessing the database, but a way for normal users to set the bot up is coming soon:tm:.

## Yes
As you can see, the bot is very much in an alpha state and until I sort out the issues it shouldn't be relied on.