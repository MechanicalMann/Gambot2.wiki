Whenever Gambot responds to an input, her response may contain variables (except
responses to commands).  Like factoids, variables can contain multiple values,
and Gambot will randomly select a value when she responds.

To use a variable in a response, reference it by prefixing the name of the
variable with `$`.  So, to use a variable called `vehicle` in a factoid reply,
you would type `$vehicle`.

For example:

```
Alice: gambot, beep beep <reply> Baby, you can drive my $vehicle!
Gambot, Ok, Alice.
...
Bob: beep beep
Gambot: Baby, you can drive my tractor-trailer!
```

## Defining Variables

The syntax for defining a new variable is the same syntax as adding a value to
an existing variable.  Essentially, even if a variable does not exist yet, you
can still add values to it.

```
add value var val
```

Where `var` is the name of the variable, and `val` is the value you wish to add.

For example:

```
add value vehicle hovercraft
```

Variable values can contain references to other variables. If Gambot detects an infinite recursion, though, she will not substitute the variable with any value.

Adding variable values is a command, so you must address Gambot directly.

## Variable Types

Gambot understands some of the rules of English grammar and can transform verbs
and nouns even when they're in variables. To enable this behavior, you can set
the type of a variable to be either a `noun` or a `verb`.  You can tell Gambot
what type a variable is with the command `var X is a Y`, where X is the name of
the variable, and Y is either `noun`, `verb`, or `var`.  Use `var` to unset a
previously assigned type from a variable.

```
var vehicle is a noun
```

Once this is done, you can use the variables in factoids by conjugating or
declining the variable name as though it were a verb or noun.

As an example, assume you have a variable named `noun`.  You can use this in a
factoid and make it plural by appending `s`, like so: `$nouns`.  Gambot will
attempt to pluralize the noun correctly - this includes irregular forms (e.g.
if the value is `goose` gambot will substitute `geese`).

For verbs, Gambot can form the past, past participle, gerund, and third-person
present forms.

As an example, assume you have a variable called `verb`.  You can form the past
tense by appending `ed` (`$verbed`), form the participle by appending `en`
(`$verben`), form the gerund by appending `ing` (`$verbing`), and form the 
third person present by appending `s` (`$verbs`).

Conjugation of verbs works best if the values of your variables are in the first
person singular present tense form.  Pluralization of nouns works best if the
values of your variables are in the singular form.

## Irregular Nouns and Verbs

Gambot may not know all of the irregular nouns and verbs out there.  She will
make her best guess, but sometimes you'll need to teach her an irregular form.
The way to do so is with the command `irregular X Y Z`, where X is the part of
speech that is irregularly formed (`plural` if it's a noun, and either `past`,
`participle`, `gerund`, or `present` for verbs); Y is the base form that you
have in one of your variables, and Z is the irregular form.

For example:

```
irregular past go went
irregular participle go gone
irregular plural octopus octopodes
```

## Magic Variables

"Magic" variables are pre-defined variables that are handled by Gambot or one
of her modules. Module-specific variables are described in each module's documentation.

Gambot's core modules also come with several useful magic variables.

### People Variables

People variables are used to refer to other chat users in a response.

| Variable | Value |
|---|---|
| `$someone` | A random person who has been recently active in the current channel. |
| `$who` | The name of the person whose message triggered the response. |
| `$to` | The intended recipient of the message. Either the first person tagged or whatever comes before a `:` at the start of the message (e.g. "the concept of time: get rated"). If none exists, will fall back to `$someone`. |

### Pronoun Variables

The counterpart to people variables are the pronoun variables.  When you refer to someone in a response using a variable and want to refer to them again using a pronoun, it is recommended that you use these variables.

Chat users can change which pronouns Gambot uses to refer to them by setting their [pronoun preferences](Pronoun-Preferences).

To use pronoun variables, you have multiple options depending on the part of speech you wish to use.

| Part of Speech | Variables |
|--|--|
| subjective | `$subjective`, `$they`, `$shehe`, `$heshe`, `$she`, `$he`, `$it` |
| objective | `$objective`, `$them`, `$herhim`, `$himher`, `$her`, `$him` |
| determiner | `$determiner`, `$their`, `$herhis`, `$hisher`, `$his`, `$her`, `$its` |
| possessive | `$possessive`, `$theirs`, `$hershis`, `$hishers`, `$hers` |
| reflexive | `$reflexive`, `$themself`, `$herhimself`, `$himherself`, `$herselfhimself`, `$himselfherself`, `$herself`, `$himself`, `$itself` |

## Listing Variable Values

To list all of the values Gambot knows for a variable, use the command
`list var X`, where X is the variable name.  Gambot will respond with the values
associated with that variable in the format `(#X) Y` where X is the ID of the
variable in Gambot's database and Y is the value.  As with factoids, if there
are too many values to list in a message, Gambot will reply with a link to a
file where all values are listed.

```
Alice: Gambot, list var vehicle
Gambot: vehicle: (#78) car, (#90) truck, (#127) tractor-trailer
```