# Welcome to the SuitsBot FAQ

## What is SuitsBot?
SuitsBot is a Python-based Discord Bot written using the [Rapptz's Discord.py Library](https://github.com/Rapptz/discord.py). It's primary function is to add color to server conversations through call-and-response tags, text manipulation, and audio clips playable in voice channels. It also can hold data tables for users, allowing for long term data storage or tracking lists.

## What are SuitsBot's commands?
SuitsBot contains 16 public commands:
* **[help](https://github.com/DWCamp/SuitsBot/wiki/help)** - Responds with a long message explaining the bot's purpose and available commands
* **[aes](https://github.com/DWCamp/SuitsBot/wiki/aes)** - Takes in text below 25 characters in length and repeats it back in all-caps, bolded, printed horizontally and vertically, with spaces in between each character
* **[anime](https://github.com/DWCamp/SuitsBot/wiki/anime)** - Searches [AniList.co](https://anilist.co)'s database for information about a show or character
* **[bestGirl](https://github.com/DWCamp/SuitsBot/wiki/bestGirl)** - A short cut to a user's 'BestGirl' list. Has all the same functionality as 'list'
* **[code](https://github.com/DWCamp/SuitsBot/wiki/code)** - Allows users to run arbitrary code in several dozen languages
* **[hello](https://github.com/DWCamp/SuitsBot/wiki/hello)** - The bot responds to a hello
* **[leave](https://github.com/DWCamp/SuitsBot/wiki/leave)** - Kicks the bot out of its current voice channel
* **[list](https://github.com/DWCamp/SuitsBot/wiki/list)** - Allows users to create numbered lists with titles and thumbnails as well as edit existing lists
* **[meow](https://github.com/DWCamp/SuitsBot/wiki/meow)** - Shows a random picture of a cat using the [Random.cat service](http://random.cat/)
* **[nasa](https://github.com/DWCamp/SuitsBot/wiki/nasa)** - Shows NASA's Astronomy Picture of The Day and its description
* **[rand](https://github.com/DWCamp/SuitsBot/wiki/rand)** - A library of pseudorandom functions, including dice rolls and coin flips
* **[say](https://github.com/DWCamp/SuitsBot/wiki/say)** - Plays back stored audio clips in voice using associated keywords. If the bot is not in a voice channel with the user, it will automatically join them
* **[tag](https://github.com/DWCamp/SuitsBot/wiki/tag)** - Allows a user or server to associate one piece of text with another, allowing for URLs, obscure unicode characters, or long text passages to be made quickly accessible
* **[wiki](https://github.com/DWCamp/SuitsBot/wiki/wiki)** - Searches Wikipedia for a search term, returning the opening paragraph, the full text, or specific sections
* **[wolf](https://github.com/DWCamp/SuitsBot/wiki/wolf)** - Asks Wolfram|Alpha a question
* **[woof](https://github.com/DWCamp/SuitsBot/wiki/woof)** - Shows a random picture of a dog using the [Dog.ceo Random Dog API](https://dog.ceo/dog-api/)
* **[youtube](https://github.com/DWCamp/SuitsBot/wiki/youtube)** - Searches YouTube for a provided video title

SuitsBot also has several hidden commands:
* **claire** - Records the number of times that a friend of mine states that he will be forever alone. This is a personal command I included, but it serves as a good skeleton for any incrementing counter command
* **dev** - Serves as a catch-all for bot developer functionality. Lists channel IDs and stored diagnostic information
* **join** - Joins the user in voice
* **preferences** - A preferences pane for modifying the bot's function without needing to restart
* **yes** - Posts the ["YES! YES! YES!" JoJo's meme](https://www.youtube.com/watch?v=sq_Fm7qfRQk) in chat
* **yiff** - Finds a random image from e621.net and posts it on a specific channel along with a randomly selected quote relating to furry culture. **WARNING** This image is almost always extremely NSFW

## What else does it do?
I'm glad you asked
* Automatically detects and presents links to subreddits when they are mentioned in chat (e.g. 'I found this on /r/programmerhumor')
* Track the frequency of swearing for each user, purely for the sake of information
* Provides high-fives

## Why do some of the subcommands have dashes and some don't?
It's just a personal syntax choice, but it comes down to what the subcommands do for each command. If the subcommands modify the base action, they have dashes, like command line arguments. If they are separate actions themselves, then they stand alone, like function names in a programming language. An example of a command that has dashes is the `tag` command. The subcommands `-u` and `-edit` modify _how_ the command should execute. A command without dashes is `list`. The subcommands `add` and `swap` perform entirely different functions than the base `!list` command.

## Can I steal SuitsBot?
Of course. Individual chunks of code like individual commands or 3rd party API usage can be taken for educational or not-for-profit reasons, but please provide some form of attribution in your documentation if you copy the majority of the bot's codebase unedited or host a clone on your own server

## What does this bot need to run besides its source code?
Several things.
* A working Discord bot token in the OAuth.txt file
* All python libraries listed in the "For core functionality" import section are required for the bot to run
* Libraries listed in the "For commands" import section are needed for one or more of the commands
* A MySQL database is required to hold information for _lists_, _bestGirl_, _tags_, and other commands
* The folder of sound files is necessary for _say_, as is the opus library

More information about dependancies can be found in each command's documentation