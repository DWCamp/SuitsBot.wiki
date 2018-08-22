# `rand` Command

## What does it do?
Randomizes things

## Description
This command has no explicit utility, but contains 7 subcommands used for randomization in several circumstances.

### Note
This command is only pseudorandom and not cryptographically secure

## Subcommands
* `help` - Shows the help embed
* `coin` - Flips a coin and says whether it's heads or tails
* `item <A>, <B>, <C>...` - The bot will randomly select an element from the comma separated list
* `num` - Returns a random decimal from 0.0 to 1
* `num <A>` - Returns a random integer from 0 to `A` (inclusive)
* `num <A> <B>` - Returns a random integer from `A` to `B` (inclusive on both ends)
* `roll <num>d<sides>,...` - Rolls `num` number of dice, each with `sides` number of sides. Multiple groups can be added in a comma separated list

## Alaises
rand, random, ran, randmo

## Dependencies
* **random library** - Generates the random numbers which power the command

## Related methods
* `stripCommand()` - Used for parsing subcommands
* `returnRandomElement()` - Used in multiple subcommands to choose between options
* `dictToEmbed()` - Creates the help embed

## Examples
* `!rand coin` - Returns the result of its coin flip
* `!rand item Red, Blue, Green, Orange` - Returns a random element from the list of "Red", "Blue", "Green", and "Orange"
* `!rand num` - Returns a random decimal between 0 and 1
* `!rand num 4` - Returns a random integer between 0 and 4 (inclusive)
* `!rand num 100 200` - Returns a random integer between 100 and 200
* `!roll 4d6, 2d10` - Returns the result of rolling 4 dice with 6 sides, 2 dice with 10 sides, and the sum of both results