# `tag` Command

## What does it do
Call and response

## Description
Allows the user to pair a message or attached image with a key. These keys can then be used to have the bot respond with the associated content. By default, keys are server wide, but by using the user list command (-u, e.g. !tag -u [base] All your base are belong to us) the user can specify personal keys. This allows a user to store a different value for a phrase than the server value and to make keys that will be available for that user across servers and in DMs.

## Subcommands
* `-ap [<key>] <value>` - Appends `value` to the end of the tag stored at `key` without erasing the existing data
* `-apnl [<key>] <value>` - Appends `value` to the end of the tag stored at `key` after a line break without erasing the existing data (useful for adding bullet points)
* `-edit [<key>] <value>` - Overwrites the value stored at `key` and replaces it with `value`
* `-help` - Shows the help embed
* `-ls` - Lists all of the tags within the requested domain
* `-rm <key>` - Removes the tag at the selected key
* `-u` - Selects the user domain (the default domain is global)

## Aliases
tag, tags, Tag, Tags

## Dependencies
* **MySQL database** - Stores the [tags table](https://github.com/DWCamp/SuitsBot/wiki/MySQL-Database)
* **mysql.connector library** - Used for interfacing with the MySQL database

## Related methods
* `dictToEmbed()` - Creates the help embed
* `parseApos()` - Prevents unicode problems with the multiple different kinds of apostrophes
* `parseKeyValue()` - Parses the tag from the value
* `stripCommand` - Separates command call from subcommand parameters
* `updateTagAdd()` - Adds a tag to the database
* `updateTagEdit()` - Edits database entry for a tag
* `updateTagRemove()` - Removes a tag from the database

## Examples
* `!tag [yes] https://www.youtube.com/watch?v=sq_Fm7qfRQk` - Stores the provided url as a global tag with the key "yes"
* `!tag -u [yes] https://www.youtube.com/watch?v=P3ALwKeSEYs` - Stores the provided url as a user tag with the key "yes"
* `!tag i guess` - The bot responds with whatever text or image was stored with the key "i guess" for that server
* `!tag -u take it` - The bot responds with whatever text or image that user stored with the key "take it"
* `!tag -ls` - Lists all of the tag keys for that server
* `!tag -u -ls` - Lists all of a user's tag keys
* `!tag -rm how dare you` - Removes the key "how dare you" from the server's tag list
* `!tag -rm -u off` - Removes the key "off" from a user's tag list
* `!tag -apnl [update] > Decreased memory usage by 20%` - Adds a new line then appends the text "> Decreased memory usage by 20%" to the server's tag with the key "update"
* `!tag -u -ap [rules] but only on weekends` - Appends the text "but only on weekends" to the end of the user's tag with the key "rules"
* `!tag -edit [i guess] https://cdn.discordapp.com/attachments/341428321109671939/451037548014206976/image.png` - Replaces the value of the server's "i guess" tag with the provided url