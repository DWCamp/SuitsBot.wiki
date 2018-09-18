# `wiki` Command

## What does it do?
Searches Wikipedia

## Description
Searches wikipedia for an article with the title provided and returns the opening section or the full article text. Additionally, it can return the sections of an article or the text of a designated section.

For ease of use, all commands can be shortened to their first letter (e.g. !wiki -s [History] Discord (software))

## Subcommands
* `-help` - Shows a detailed help embed for the command and all subcommands
* `-full <title>` - Displays the full extract of the article, not just the opening paragraph, up to the embed character limit
* `-sections <title>` - Displays the list of section titles for the article
* `-sections [<section>] <title>` - Finds the article title `title` and displays the section of the article titled `section`

## Alaises
wiki, wikipedia, Wikipedia, Wiki, WIKI

## Dependencies
* **aiohttp library** - Queries the Wikipedia API
* **urllib.parse library** - Needed for the `quote()` method, which formats text for urls

## Related methods
* `dictToEmbed()` - Creates the help embed message
* `get_JSON_with_GET()` - Used to get API data from Wikipedia
* `parseKeyValue()` - Separates section title and article title
* `stripCommand()` - Needed for parsing subcommands
* `stripHTMLTags()` - Reduces HTML clutter from extracts
* `trimToLenth()` - Used in `Anime` class to protect against exceeding size limits for embeds

## Examples
* `!wiki Abraham Lincoln` - Fetches the first paragraph of Abraham Lincoln's Wikipedia page
* `!wiki -full SR-71 Blackbird` - Fetches the full opening section to the page on the Lockheed Martin SR-71 Blackbird
* `!wiki -sections Linkin Park` - Lists the sections in the article on Linkin Park
* `!wiki -s Linkin Park` - An alternative format for the example above
* `!wiki -s [Legacy] Wordsworth McAndrew` - Shows the section title "Legacy" for the Wikipedia article on Wordsworth McAndrew