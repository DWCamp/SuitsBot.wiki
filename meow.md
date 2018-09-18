# `meow` Command

## What does it do?
Cat.

## Description
The bot will show a random picture of a cat, gathered from the [Random.cat](http://random.cat/) website. For reasons I can not ascertain, this API will fail about 52% of the time, sometimes many attempts in a row. To get around this, the bot stores the next valid url, and whenever a picture is requested, the bot shows the stored url and then pre-fetches another. This allows the delay of API access and possible failure to be moved after the bot responds to the command

## Alaises
meow, cat, moew, mewo, nyaa, nyan

## Dependencies
* **MySQL Database** - Used to store the pre-fetched URL in case of a restart [(See documentation)](https://github.com/DWCamp/SuitsBot/wiki/MySQL-Database)
* **mysql.connector library** - Library for interfacing with MySQL database
* **aiohttp library** - Used for fetching the image

## Related methods
* `getMeowImageURL()` - URL pre-fetch method
* `get_JSON_with_GET()` - Used by `getMeowImageURL()` to query the API
* `cacheMeowSuccessRate()` - Tracks the failure rate of the Random.cat API
* `cacheMeowURL()` - Stores the url in the MySQL database

## Examples
* `!meow` - Shows a picture of a cat