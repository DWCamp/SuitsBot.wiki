# `wolf` Command

## What does it do?
Asks questions

## Description
Accepts plaintext questions and submits them to [Wolfram|Alpha](http://www.wolframalpha.com) using their [Simple API](https://products.wolframalpha.com/api/). The bot will then provide the API's response.

### Note
This API will pull geographic data from the server sending the request, so information about things like distances, time, and weather will be relative to the location of the server running the bot.

## Alaises
wolf, wolfram, wA, Wolfram, WolframAlpha, wolframAlpha, woflram, wofl

## Dependencies
* **aiohttp library** - Used for querying the API

## Related methods
* `stripCommand` - Used for separating the question from the command

## Examples
* `!wolf sqrt(2)` - Asks Wolfram|Alpha what the square root of 4 is (Spoiler alert: it's 2)
* `!wolf What's the population of Namibia?` - Asks for the population of Namibia (2.43 million people, apparently)