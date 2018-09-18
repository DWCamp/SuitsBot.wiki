# `bestGirl` Command

## What does it do
Manages your best girl list

## Description
A dedicated command for modifying a user's `BestGirl` list. As with the more general `list` command, it allows for the storage of a user created table. In this case, the table is intended for listing and ranking the best female characters in any media, typically anime. While this command only shows the table, it inherits all of `list`'s subcommands for list management. The list below contains only the differences between `bestGirl` and `list`. See [the page on the list command](https://github.com/DWCamp/SuitsBot/wiki/list) for more detailed information

## Subcommands
* `curr`, `create`, `drop`, and `use` - These subcommands have been removed
* `clear` - Does not require an ID
* `show <user mention>` - Now takes a user mention as a parameter and returns that user's best girl list

## Aliases
bestGirl, bestGirls, bestgirl, bestgirls, bestGrils, bestgril. bestgrils, bestGril, bg, BG

## Dependencies
* **MySQL Database** - Stores all list information [(See documentation)](https://github.com/DWCamp/SuitsBot/wiki/MySQL-Database)
* **mysql.connector library** - Library for interfacing with MySQL database
* **listHelper class** - Shared class with `list()` which runs all list management

## Related methods
* `dictToEmbed()` - Creates the help embed

## Examples
* `!bestGirl` - Shows user's best girl list
* `!bestGirl add Tohru` - Adds Tohru to the bottom of the user's list
* `!bestGirl add [2] Taiga Aisaka` - Adds Taiga Aisaka to the second index of the user's list
* `!bestGirl thumbnail https://i.kym-cdn.com/entries/icons/original/000/015/721/452.gif` - Changes the list thumbnail to the image at the url provided
* `!bestGirl show @UrMumGay#6969` - Show's the best girl list for the user UrMumGay
* `!bestGirl swap 4 15` - Swaps the positions of the elements at indices 4 and 15
* `!bestGirl title Your waifus are trash and so are mine` - Changes the title of the user's list to "Your waifus are trash and so are mine"