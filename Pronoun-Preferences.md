Gambot is able to refer to other chat users in factoids and other responses using the variables `$to`, `$who`, and `$someone`.  You might wish to refer to these people in the same response using a [pronoun variable](https://github.com/malorisdead/Gambot2/wiki/Variables#pronoun-variables), but since you don't know who Gambot will select you don't know what pronoun to use.

Luckily, Gambot can remember users' personal pronoun preferences and substitute them correctly for you.

## Setting Your Pronoun Preference

By default, Gambot will use "they/them" to refer to everyone she doesn't know pronouns for.  You can change what pronouns Gambot uses to refer to you by using the command `I go by X`, where X is the identifier of a class of English pronouns (see below).

You can select any number of pronouns as your preference.  If you select more than one, Gambot will randomly choose from your preferred pronouns whenever you're tagged in a response.

## Removing a Pronoun Preference

If you no longer want Gambot to use a certain pronoun to refer to you, you can remove that pronoun preference with the command `I don't go by X`, where X is the identifier of the pronoun you don't want to be called by.  You can also use `I no longer go by X` and `I do not go by X` if you prefer.

```
Alice: Gambot, I no longer go by she.
Gambot: Ok, Alice.
```

## Default Pronouns

By default, Gambot knows the following pronouns:

| Identifier | Pronouns |
|--|--|
| they | they, them, their, theirs, themself |
| one | one, one, one's, one's, oneself |
| she | she, her, her, hers, herself |
| he | he, him, his, his, himself |
| it | it, it, its, its, itself |
| e | e, em, es, es, emself |
| ey | ey, em, eir, eirs, eirself |
| hu | hu, hum, hus, hus, humself |
| peh | peh, pehm, peh's, peh's, pehself |
| per | per, per, per, pers, perself |
| sie | sie, hir, hir, hirs, hirself |
| thon | thon, thon, thons, thons, thonself |
| ve | ve, ver, vis, vis, verself |
| xe | xe, xem, xyr, xyrs, xemself |
| yo | yo, yo, yo's, yo's, yosself |
| ze/hir | ze, hir, hir, hirs, hirself |
| ze/mer | ze, mer, zer, zers, zemself |
| ze/zem | ze, zem, zes, zes, zemself |
| ze/zir | ze, zir, zirs, zirself |
| zhe | zhe, zhim, zher, zhers, zhimself |

## Teaching Gambot New Pronouns

You can teach Gambot new pronoun sets using the command `add pronoun X: Y`, where X is the identifier of the pronoun (what people will use when they say "I go by..."), and Y is a list of the pronouns in the following order: _subjective, objective, determiner, possessive, reflexive_.  For examples, see the table above; they are in the correct order.  The pronouns in the list may be separated by commas, spaces, or forward slashes (`/`).

To add a new pronoun, the identifier must be unique.  You cannot overwrite an existing set of pronouns.

```
Alice: Gambot, add pronoun se: se, sim, ser, sers, serself
Gambot: Ok, Alice.
Carol: @gambot, I go by se
Gambot: Ok, Carol.
```
