Gambot will listen for times when multiple messages are repeated in the channel
that are exactly the same.  The more repeated messages in the chain, the more
likely Gambot will jump in and reply with the same message.

```
-> A new user has joined the chat!
Alice: hi!
Bob: hi!
Carol: hi!
Dan: hi!
Gambot: hi!
```

## Configuration

You can alter the chance that Gambot will chime in on a message chain by setting
the value of `MessageChainBaseChance`, which is the base percentage chance 
(expressed as a decimal value from 0 to 1) that Gambot will reply after the
first repeated message.  You can also change `MessageChainMultiplier`, which
will adjust how much each repeated message affects the chance she will respond.
The default value of `MessageChainBaseChance` is `0.125` and the default value
of `MessageChainMultiplier` is `2`, which means for each repeated message the
chance will double.

For the curious folks, the formula for calculating whether Gambot should jump
in on a message chain is as follows:

```
    chance = baseChance * multiplier ^ (chainLength - 2)
```

Which means that for a base chance of `0.125` and a multiplier of `2`, the
chance of Gambot replying increases with the number of repeat messages thusly:

| Chain Length | Chance |
|--|--|
| 2 | 0.125 (12.5%) |
| 3 | 0.25 (25%) |
| 4 | 0.5 (50%) |
| 5 | 1.0 (100%) |

This means that with the default settings, Gambot is guaranteed to reply after the 5th message in a chain of repeated messages.