Sometimes, Gambot can glitch out, and the effect is almost like someone using a phone keyboard with bad autocorrect, or like [someone](https://github.com/mohammedh123) was too lazy to lift their hand from the keyboard and held down a key for a strange amount of time.  Who would do something like that?

This is a message post-processor that will randomly transform a response by glitching it up a bit.  The chance of further glitching increases with the number of glitches that occur.  Responses to commands will bypass this (and all response transformers).

There are three categories of "monglings" that can occur:

- "Swaps" or autocorrect-style word swaps
- "Spaces" or moving a space to be inside of an adjacent word
- "Letters" or randomly-repeated home-row key letters in the middle of words

## Configuration

There is a global chance that a mongling will occur to a message, and within that each category of mongling has its own percentage chance of occurring.  Each of these chances is increased based on whether the mongling has occurred already and how far into the message we've gotten, so that as the message continues it's more likely to be seriously messed up.

All of the chances in these config settings are expressed as integers, representing human-readable percentages (out of 100 as opposed to out of 1).

- `PercentChanceOfMongling` is the base percent chance of any mongling happening.  Default is `1`.
- `PercentChanceOfMongledSwaps` controls the chance that the mongled message will include swapped words.  Default is `66`.
- `PercentChanceOfMongledSpaces` controls the chance that the mongled message will include swapped spaces.  Default is `75`.
- `PercentChanceOfMongledLetters` controls the chance that the mongled message will include stretched-out sequences of home row letters.  Default is `99`.

## Adding Swaps

Gambot comes pre-loaded with some common autocorrect fails, but you can teach her more.  Like variables and factoids, each word can have multiple swaps, and Gambot will randomly choose between the available values.

**Coming Soon**