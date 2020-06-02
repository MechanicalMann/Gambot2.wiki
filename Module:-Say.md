## Say What?

Gambot will listen for short messages of the form `say X`, `say X?`, or `say X!`, where X is a single word.  She will then respond with `X`, `X?`, or `X!`, matching the original punctuation.

```
Alice: Say something!
Gambot: Something!
```

## Saying a Phrase

You can ask Gambot to say anything by using the command `say "X"` where X is the word or phrase you want Gambot to repeat back to you.  This phrase must be enclosed in double quotes (you do not need to escape double quotes within the phrase).  Gambot will handle all variables in this phrase, so it's useful for testing out factoids and replies before creating them.

```
Alice: Gambot, say "Baby, you can drive my $vehicle!"
Gambot: Baby, you can drive my unicycle!
```
