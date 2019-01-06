The engine uses the following syntax to transform text so as to handle things like custom names, the substitution of correct pronouns for characters of player-selected gender, and changes in response to storyline progress. (For the latter item, this is not the exclusive way of doing so, just a way of making it easier for scenario developers, and thereby to discourage immersion-breaking unresponsiveness to storyline events.)

## Markup for Dynamic Text

Conventionally, `[he], [his], [him], [hers]` are gendered pronouns for the player-defined character. (Using a mix of masculine and feminine to get all required grammatical forms, e.g. you say `the dog was his` but `the dog was hers`, not *`the dog was her`.)

e.g. `"I just saw [him] over there."` becomes `"I just saw her over there."` or `"I just saw him over there."` depending on the gender of the player character.

`[Trainer]` - the trainer character's first name. (Jack, or Jill, depending on which the player picks.) 

`[Rival]` - the sibling/rival's name. (Jack if the player picked Jill, and vice versa.)

`[gang_defeated][A|B]` alternative text based on a storyline progress variable (`gang_defeated` in this example.) A is the result if the variable is `0`, B if the variable is `1`, C (if it were there) if `2`, etc. Typically, it is just a `boolean` in which case `false` is the first entry and `true` is the second. (Which might be contrary to intuition, but makes sense if you understand that `false` is interpreted here as 0 and `true` as `1`.) If the variable index is out of range, it is not an error - the index "saturates" at the first alternative if the variable is below zero, and at the last alternative if the variable is greater than or equal to the length of the list of alternatives.

`[A|B|C]` - random alternatives. E.g. `[Hello!|Hi!|'Sup?]`
Alternatives can be empty or duplicated, e.g. `[B|A|A|||]`, duplication allows crude adjustment of the probability each each alternative list item is equally likely. An empty alternative list item naturally results in null text output.  

## Access to Story Variables from Scenario Scripts

All story variables are accessed through the single instance of the `StoryContext` class created when a new game is begun. Conventionally, it is called `sc`. E.g. `sc.gang_defeated = true;` might be included in a script that is triggered when the player has defeated a gang. 
Story variables can also be accessed with `[]`, e.g. `sc[charnames[i]] = "Bob";`

Text that is to be explicitly processed by the `StoryContext` is passed through the `process` method, thus:
`let mytext = sc.process(template);`
You can also specify an object of local story variables, which do not persist:
`let mytext = sc.process(template, shopkeeper.text_locals());` 

