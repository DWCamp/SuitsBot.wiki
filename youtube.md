# `youtube` Command

## What does it do?
Searches YouTube

## Description
Queries the YouTube Data v3 API for a video with a the provided title and replies with a link to the first result. The search is limited to English videos that can be embedded, so the video this command finds may not always be the same as the first result a human receives on the website

## Alaises
yt, YT, YouTube, youTube, Youtube, ytube, yuotube, youube, youbue

## Dependencies
* **aiohttp library** - Required for accessing URLs
* **YouTube API Key** - A required parameter in the URL for authenticating the API request, found in the suitsBotOAuth.txt file

## Related methods
* `stripCommand()` - Used to parse the input
* `get_JSON_with_GET()` - Used to query the YouTube API

## Examples
* `!youtube ABABA Gang` - Searches YouTube for a video with the title 'ABABA Gang' and returns a link to the first result
* `!youtube` - This performs a search for an empty string. This query will work but has no determinant result