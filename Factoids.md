Gambot will remember useful factoids about topics, and reply with a random
factoid whenever the topic is mentioned.  Anyone can teach Gambot new factoids.

The trigger phrase for a factoid will match against the entire contents of a
message.  Gambot does not support partial matching.

## Trigger Phrase Length

By default, Gambot will only reply to trigger phrases of 6 or more characters.
This is configurable by setting the config `FactoidTriggerLength` to any number
you like.  Beware of setting it too low, though, as rowdy folks can easily abuse
this, especially if people in your chat are fond of common phrases like "lol".

You can bypass the factoid trigger length by addressing Gambot directly.

## Teaching Gambot a Factoid

Teaching Gambot a factoid is a command, so you must address Gambot directly.

The syntax for teaching Gambot a factoid is `trigger <verb|reply> reply`.

- `trigger` is the phrase that you wish to trigger the factoid.  Trigger phrases
are case-insensitive.
- The second argument can be either:
    - `<reply>`, which will cause Gambot to respond with the contents of `reply`
    in a message.
    - Or any other single word verb, which will cause Gambot to repeat the
    trigger phrase, the verb itself, and the contents of the reply.
- The `reply` is what you want Gambot to say.

You can (and are encouraged to) add multiple factoids for the same trigger 
phrase.  Whenever she replies, Gambot will select from the available factoids
randomly.

#### X reply Y

Example:

```
gambot, greetings! <reply> Hello!
```

Now, whenever someone says `Greetings!`, Gambot will reply `Hello!`.

#### X is Y

Example:

```
gambot, danger <is> my middle name!
```

Now, whenever someone says `danger`, Gambot will reply, `Danger is my middle name!`

#### X Y Z

You can use any verb you like (other than `reply`) when defining a factoid.

```
gambot, nobody <knows> what's going on...
```

Now, whenever someone says `nobody`, Gambot will reply, `Nobody knows what's going on...`

## Searching for Factoids

You can search for factoids associated with a trigger phrase by addressing
Gambot and saying `literal` followed by the trigger phrase.  Gambot will reply
with a list of all of the facts she knows about that trigger phrase, in the
format `(#ID) <Y> Z`, where `ID` is the ID number of the factoid in Gambot's
database, `Y` is the verb, and `Z` is the reply.

```
Alice: gambot, literal danger
Gambot: danger: (#123) <reply> Danger! Danger! High voltage!, (#456) <is> my middle name!
```

If the list is too long, Gambot will write all of the factoids to a file and
provide a link to that file.

## Remembering the Last Factoid

Asking `what was that?` will prompt Gambot to reply with the last factoid that
she sent to the current channel, using the literal format above.

```
Alice: Gambot, what was that?
Gambot: Alice, that was (#123) danger <reply> Danger! Danger! High voltage!
```

## Forgetting Factoids

Removing a factoid is simple, as long as you have the ID of the factoid from
one of the literal commands above. You can use the command `forget #X` to tell
Gambot to forget a factoid, where X is the ID number of the factoid you wish to
forget.