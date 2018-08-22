# `woof` Command

## What does it do?
Dog.

## Description
The bot will show a random picture of a dog, gathered from the [Dog.ceo Random Dog API](https://dog.ceo/dog-api/). Because this API has a negligible rate of failure, it does not need to be pre-fetched like the [meow command](https://github.com/DWCamp/SuitsBot/wiki/meow). 

## Alaises
woof, dog, doggo, wof, woofer, wouef

## Dependencies
* **aiohttp library** - Used for fetching the image

## Related methods
* `getJSON()` - Used by `getMeowImageURL()` to query the API

## Examples
* `!woof` - Shows a picture of a dog