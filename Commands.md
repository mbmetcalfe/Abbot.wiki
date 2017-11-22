# Commands
## Introduction
This is a list of the commands that can be used to control Abbot. 

Every command starts with the prefix that  has been configured on the server. This page assumes your prefix is ?, the default.

The commands will be formatted as follows:
`?command <required> [optional] [multiple | choice | argument]`

When a command has arguments, do not include the brackets ([] or <>) when using the command.  If an argument starts with an @ (e.g. [@user|@channel]), the argument should be a user (or channel) mention.

***
## `?choose <option1> <option2> ... <optionN>`
Have Abbot choose a random option from the provided list.

### Arguments:
* `<optionN>`: An option to be randomly chosen.

## `?clean [range]`
Removes up to [range] messages the bot has posted in chat. Default: 50, Max: 1000.
### Arguments:
* `[amount]`: The number of messages to search through to remove Abbot's messages (and the messages used to invoke Abbot if the Abbot has _Manage Messages_ permissions).
### Example:
`?clean 200` -  Will cause Abbot to search through and clean 200 of its messages and invoking messages (if config enabled).

## `?event <opt_in|address|size|status>`
Manage your information regarding the event.
### Sub-Commands:
`opt_in`: Opts you into the event.

Usage: `?event opt_in`

`address`: Adds your mailing address.  Separate each "line" of your address by a comma.

Usage: `?event address <address line1, address line2, city, province, postal code>`

Example: `?event address 55 My Street, P.O. Box 123, City Ville, NS, A2B3B4`

`size`: Adds your shirt size.

Usage: `?event size Your Size`

Example: `?event size Medium`

`status`: reports your status for the event.

Usage: `?event status`

## `?idea <idea>`
Submit an idea for a command or function that Abbot could learn.

### Arguments:
* `<idea>`: An potential idea/comment on Abbot's functionality/commands.
### Example:
`?idea Make Abbot sing Happy Birthday to me on my birthday.`

## `?pick`
Pick a random non-bot user from the server.

## `?ping`
Test Abbot's latency.

## `?presence <text>`
Change Abbot's status text.

### Arguments:
* `<text>`: The set for Abbot's status.
### Example:
`?presence with your mind...` - This will change Abbot's status to "Playing with your mind..."

## `?roll [XdY]`
Rolls a dice in XdY format.
### Arguments:
* `[XdY]`: A textual representation of how many dice to roll and how many sides where X = # of dice; Y = # of sides.
### Example:
`?roll 2d6` - This will have Abbot roll two six-sided dice.

## `?sendall <message>`
Send a message to all servers Abbot is connected to.
### Arguments:
* `<message>`: The message to send.

## `?setname <name>`
Changes Abbot's username.
**Note:** This operation is limited by Discord to twice/hour.
### Arguments:
* `<name>`: The name to set as the new username.

## `?setnick <nick>`
Changes Abbot's nickname.
### Arguments:
* `<nick>`: The new name to set as the nick name.

## `?setavatar <url>`
Changes Abbot's avatar picture.
### Arguments:
* `<url>`: The URL of the picture to use.

## `?whoami`
Displays some information about your Discord user.