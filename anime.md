# 'anime' Command
***


## What does it do?
Provides information about anime

## Description
A search tool for anime shows and characters. This command uses the [AniList.co API](https://github.com/AniList/ApiV2-GraphQL-Docs) to return details on the search term provided for the show/character whose name is provide with the command (e.g. `!anime Kill la Kill`). For shows, information like a show description, air date, rating, and genre information will be returned. For characters, the bot provides a description, their nicknames, and the media they've been in.

The bot uses a synonym engine to make it easier to find popular characters and allow for searching for entries using unofficial nicknames (e.g. `!anime klk` redirects to `!anime Kill la Kill`). The bot's synonym table can be modified by users to allow for a more complete table of synonyms

Subcommands can be added after the command invocation to alter the function of the bot (e.g. `!anime -char Ryuko Matoi`)

## Subcommands
* `-help` - Shows a detailed help embed for the command and all subcommands
* `-add [<Synonym>] <Search value>` - Adds a synonym to the list. The command will now search for `Search Value` when a user types in `Synonym`. Can be used with the `-char` command to create character synonyms. `<Synonym>` also supports semicolon-delinated lists to correct multiple different terms to the same `Search value`
* `-char` - Searches for characters instead of shows
* `-info` - Shows the complete details for an anime. Has no effect on `-char` searches
* `-ls` - Lists the show synonym table. If used with the `-char` command, it lists the character synonym table
* `-raw` - Ignores synonym correction for search term
* `-remove <Synonym>` - Removes a synonym from the list. Can be used with the `-char` command to remove character synonyms. Every synonym is unique, obviously, so there is no need to specify the search value it is paired with

## Alaises
anime, ani, Anime, animu, aniem, anilist, AniList

## Dependencies
* **aiohttp library** - Makes asynchronous REST API requests
* **MySQL database** - Stores synonym table
* **Anime class** - Custom datatype class included in bot's main file
* **Character class** - Custom datatype class included in bot's main file

## Related methods
Methods outside the command or dependancies that this command requires
* `load Synonyms()` - Loads synonyms from database at startup
* `trimToLenth()` - Used in `Anime` class to protect against exceeding size limits for embeds
* `stripCommand()` - Needed for parsing subcommands
* `dictToEmbed()` - Creates the help embed message
* `parseKeyValue()` - Used for parsing the key value pairs in synonym addition
* `addSynonym()` - Adds synonym to database
* `removeSynonym()` - Removes synonym from database
* `postJSON()` - Retrieves data from AniList API
* `flag()` and `report()` - Used for error handling

## Examples
* `!anime Full Metal Alchemist` - Searches for the show "Full Metal Alchemist" and returns the result
* `!anime -info Cells At Work` - Searches for the show "Cells at Work" and returns every data field AniList has
* `!anime -add [Naked Neko Waifu] Spice and Wolf` - Adds the synonym "Naked Neko Waifu", which will now correct to "Spice and Wolf" whenever a user searches for that term.
* `!anime -ls` - Lists all synonyms for show searches
* `!anime -ls -char` - Lists all synonyms for character searches
* `!anime -raw klk` - Overrides synonym correction, and will thus search for the term "klk" instead of looking for "Kill la Kill".
* `!anime -remove Comf Simulator 2018` - Removes the synonym "Comf Simulator 2018" from whatever show it was paired with
* `!anime -char -remove Worst Girl` - Removes the synonym "Worst Girl" from whatever character it was paired with