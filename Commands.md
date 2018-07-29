This page describes all available Insight commands and their functions. 

Insight commands can be prefixed with either ```!``` or ```?```. Insight has no positional arguments and instead relies on interface dialog to provide options. When prompted for a choice, Insight will request the user to enter a number corresponding to an available choice.

Commands are case-insensitive. If a user misspells or enters an invalid command, Insight will provide suggested, similar matched commands. If the user enters an unsupported command due to channel type, Insight will alert the user.

# Commands
## ```!create```
Prompts the user to select a feed type for creation in the channel. For a detailed description of feed types, see [feeds](). This command may only be used in server text channels and is unsupported in direct messages and channels that have an active feed. Use the command ```!remove``` to be able to use this command in a text channel that already has a feed service.

## ```!help```
Display all available commands for the channel or direct message. If a command is not listed here then it is unsupported by the channel. Certain commands are only supported in specific feed types or empty channels(channels without a feed).

## ```!settings```
Displays a dialog with all available options for a feed or direct message. This command displays all available modifiable options related to a feed and allows the user to select an option. If an option is not listed, the feed service does not support the option. Example of available options include:
* Start/stop a feed service 
* Delete a feed service
* Add/remove tracked entity 
* Modify tracked ship groups
* Modify mention modes

## ```!start```
Shortcut command to resume the feed if it has been paused. This function is also accessible by ```!settings``` -> ```Start feed```. 

## ```!stop```
Shortcut command to temporarily pause a feed. A paused feed will not display any new killmails or server messages of the day until it is resumed. Killmails that occur while a feed is paused will not be posted when the feed is resumed. Also accessible by ```!settings``` -> ```Pause feed```. 

## ```!remove```
Shortcut command to delete a feed in a given channel. All feed configuration are deleted for the channel. This command frees the channel for new feed availability. Also accessible by ```!settings``` -> ```Remove feed```. 

## ```!about```
Display version information, credits, and a Github repository link.

## ```!sync```
Access SSO token syncing dialog. Token syncing is a radar feed feature to sync ally contacts from EVE. Ally contacts are blacklisted from appearing as potential targets in radar feeds. The SSO token dialog has the following options in direct messages and feed services.
### Direct messages
* Add new token
     * Prompts the user to access the SSO system and authenticate. Upon successful authentication the user will be directed back to a callback landing page. The user must copy the callback URL from their browser and paste it into the conversation with Insight. Insight will verify and let the user select a subset of character, corporation, alliance standings to associate with the new token.
* Delete token
     * Displays all tokens associated with the Discord user and prompts for a token selection to delete. Upon selecting a token to delete, Insight will delete it from the database and send a POST request to ESI to revoke the token.
* Remove a token from Discord channel
     * Lists the user's tokens and the channels/servers currently using them. Prompts the user to select a channel/server to remove their token from. Upon removal, the token will no longer sync contacts for the channel.  
* Force sync
     * Force an API pull of all user tokens. Insight automatically syncs tokens on an interval so this is unnecessary.
* View my tokens
     * View all SSO tokens has for the user, number of contacts, and number of channels using the token.

### Discord text channel
* Add new token
     * Opens a conversation with the command user and prompts for a token selection. Insight will link an SSO token upon successful selection from the user. Multiple tokens can be added to channel to sync multiple alliances, corps, etc. In the case of radar feeds, Insight will merge conflicting contacts using the highest standing value to determine ally status. Example: 2 tokens have Alliance A as contact but with levels -10 and +5. Alliance A with standing +5 will be considered an ally and not an enemy.
* Remove token
     * Display all tokens synced with the channel and prompt for removal of a token. Upon selection, Insight will remove the token and all associated ally contacts from the feed's blacklist.
* Force sync
     * Updates the channel's ally blacklist. This option only updates the cached ally blacklist from contact tokens as it does not force an ESI pull. This task is automatically ran in the background so it is unnecessary to run this command.
