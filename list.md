# `list` Command

## What does it do
Manages users' lists

## Description
List creation and management. Allows users to create arbitrary lists that the bot will store. Users can then add and remove elements, modify elements, and move elements around. Lists can also have unique titles and thumbnails.

When used by itself, this command will print the currently selected list (if one exists).

## Subcommands
### General subcommands
* `curr` - Prints the ID of the currently selected list
* `help` - Shows an embed explaining all the subcommands and how to use them

### List management subcommands
* `clear <id>` - Clears the entries of a list with the specified ID without deleting the list or its title/thumbnail
* `create <id>` - Creates a new list with the ID `id`
* `drop <id>` - Deletes the list at `id`, including its title and thumbnail.
* `show` - Shows a list of all the users list IDs and the size of the lists
* `use <id>` - Sets the list at `id` as the current list

### List editing subcommands. 
These commands are all rejected if there is no current list. Any subcommand provided with an invalid index will fail
* `add <item>` - Adds `item` to the bottom of the list
* `add [<index>] <item>` - Adds `item` and the `index` rank on the list. This index must between 1 and the (length of the list + 1) or the request is rejected
* `multiadd <itemA>;<itemB>;<itemC>...` - Adds every item in a semicolon-separated list. Every item is added at the bottom of the list, in order from left to right. A closing semicolon is optional, and spaces between semicolons and item names will be removed
* `move <indexA> <indexB>` - Moves the item at `indexA` up to `indexB`. The item that was at `indexB` is moved down.
* `remove <index>` - Removes the item at `index`
* `replace [<index>] <item>` - Replaces the item at `index` with `item`
* `swap <indexA> <indexB>` - Swaps the items at the given indices
* `thumbnail <url>` - Sets the thumbnail of the list to an image at the provided url. This url must point directly to an image. GIFs are also supported
* `title <title>` - Assigns a title to the list at `id`. If none is provided, it will assign it to the currently selected list

## Aliases
ls, list, lsit, l, lists

## Dependencies
* **MySQL Database** - Stores all list information [(See Documentation)](https://github.com/DWCamp/SuitsBot/wiki/MySQL-Database)
* **mysql.connector library** - Library for interfacing with MySQL database
* **listHelper class** - In charge of list management
* **UserList class** - Custom datatype for storing a list

## Related methods
* `dictToEmbed()` - Creates the help embed

## Examples
* `!list` - Presents a user's currently selected list
* `!list clear nsp` - Clears all elements from the list, but retains the now empty list along with its title and thumbnail
* `!list curr` - Prints the currently selected list (e.g. `nsp`)
* `!list create brian` - Creates a list with the id "brian"
* `!list drop students` - Completely deletes the list with the id "students"
* `!list show` - Lists all of the user's list IDs and the size of each list
* `!list use dogs` - Sets the list with the ID "worst girls" as the current list
* `!list add Corgi` - Adds "Corgi" to the bottom of the current list
* `!list add [1] Border Collie` - Adds "Border Collie" to the first index (the top) of the current list
* `!list multiadd German Shepard; Yellow Lab; Shiba Inu; Husky;` - Adds the elements "German Shepard", "Yellow Lab", "Shiba Inu", and "Husky" to the bottom of the current list, in that order
* `!list move 2 4` - Moves the element at index 2 to index 4
* `!list remove 10` - Remove the element at index 10
* `!list replace [7] Malinois` - Replaces the element at index 7 with "Malionois"
* `!list swap 10 15` - Swaps the elements in the list at indices 10 and 15
* `!list thumbnail https://cdn3-www.dogtime.com/assets/uploads/gallery/border-collie-dog-breed-pictures/1-facethreequarters.jpg` - Sets the thumbnail of the list to the image at the provided url
* `!list title The Goodest Boys` - Sets the title of the current list to "The Goodest Boys"