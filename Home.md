Welcome to the Synth wiki! Here's a list of all the commands Synth currently supports.

### Miscellaneous

* `ping` - This just pings the bot. The bot responds with the latency of the ping. That's all it does. You can use it if the bot is being unresponsive to check if the bot is online. If the bot doesn't respond, then it's offline. 

### Information

* `help` - Displays all the available commands that come with Synth. Currently anyone can call any command listed in `help`; even commands that change the bot's settings. We're currently in the process of changing that. Additionally, you can get more information about a specific command if you specify a command as an argument for help.

### Settings

* `prefix` - Changes the bot's prefix. You can use this to view the prefix by not adding arguments or to change the prefix by adding the new prefix as an argument to the command.

* `color` - Every message the bot sends has a color on the embed. This command allows you to see what color the embeded messages are currently and allows you to change it. Colors must be in hexadecimal format (with the #) or else the color will be changed to black.

* `highlights` - Will bring up all the subcommands that relate to highlights. Currently, highlights has 2 sub commands.

    * `emoji` - Allows you to change the reaction emoji that Synth monitors for highlights.
    
    * `channel` - Allows you to change the channel that highlights are sent in.

    * `requiredtocreate` - Changes the amount of highlights emoji reactions that are required for a highlights message to be created. Changing this number will only affect messages going forward and will not check past messages if they have enough reactions to become a highlight

    * `requiredtodelete` = Changes the amount of highlights emoji reactions that are required for a highlights message to be deleted. When enough people remove their reactions from the message, then the highlights message will be deleted.
