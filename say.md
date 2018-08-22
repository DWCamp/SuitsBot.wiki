# `say` Command

## What does it do
Says things in voice

## Description
The bot will join the command issuer's voice channel (if not already in it) and play the audio clip referenced. These clips range from the soviet national anthem to Overwatch hero voice lines (Ever get that feeling of deja vu?). Two clips cannot play over each other. If all members leave a voice channel, the bot will leave as well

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