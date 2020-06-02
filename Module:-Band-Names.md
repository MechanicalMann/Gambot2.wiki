Gambot will listen for three-word phrases, and occasionally declare that one of
them will make a good band name.  From then on, she will respond to any message
containing the three first letters of the phrase with the full "band name."

For example:

```
Alice: I love computers!
Gambot: "I love computers!" would make a great name for a band!
...
Bob: ILC
Gambot: I love computers!
```

## Magic Variables

You can use the magic variables `$band` or `$tla` in factoids, which Gambot will
replace with a random band name.

## Configuration

The chance that Gambot will consider any three-word message a band name is
controlled by the configuration setting `PercentChanceOfBandName`.  By default,
this value is `5`, representing 5%.