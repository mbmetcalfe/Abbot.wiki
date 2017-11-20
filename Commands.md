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

## `?clean <amount>`
Search through the messages and remove any sent by Abbot. If the Abbot has _Manage Messages_ permission in the channel, Abbot will also remove message that invoked commands.

**Note:** `<amount>` represents how many messages to search through to remove, not the number of messages to remove.

### Arguments:
* `<amount>`: The number of messages to search through to remove Abbot's messages (and the messages used to invoke Abbot if the Abbot has _Manage Messages_ permissions). (Default: 100)
### Example:
`?clean 200` -  Will cause Abbot to search through 200 messages to find his own messages and the messages containing a command to invoke Abbot.

## `?idea <idea>`
Submit an idea for a command or function that Abbot could learn.

### Arguments:
* `<idea>`: An potential idea/comment on Abbot's functionality/commands.
### Example:
`?idea Make Abbot sing Happy Birthday to me on my birthday.`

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

## `?whoami`
Displays some information about your Discord user.