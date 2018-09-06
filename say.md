# `say` Command

## What does it do
Says things in voice

## Description
Plays an audio clip in voice. If not already in the user's voice channel, the bot will automatically join the voice channel of the user issuing the command. The bot holds a list of stored audio files which can be summoned using predefined tags (the list of tags can be viewed using the `!say -ls` command). If an audio clip is currently playing, another tag cannot be started. If all users leave the audio channel the bot is in, the bot will leave as well. If the user is not in a voice channel, the command will be rejected

## Subcommands
* `-help` - Shows the help embed
* `-ls` - Lists all known audio tags
* `-stop` - Cancels current tag. Helpful for some of the really long audio clips

## Aliases
say, voice, speak

## Dependencies
* **Opus Codec** - Required by Discord.py to communicate over voice
* **Sounds folder** - Folder containing all the sound clips referenced in the tag list

## Related methods
* `dictToEmbed()` - Creates the help embed

## Examples
* `!say omg` - Says the sound clip with the tag `omg` in voice
* `!say -ls` - Lists all audio tags
* `!say -stop` - Cancels current audio clip