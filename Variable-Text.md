The engine uses the following syntax to transform text so as to substitute correct pronouns for characters of player-selected gender and respond to storyline progress (though this is not the exclusive way of doing so, just a way of making it easier, to discourage immersion-breaking unresponsiveness to storyline events.)

`[he], [his], [him]` - gendered pronouns for the player-defined character. (Using the masculine since it has three different forms.)

e.g. `"I just saw [him] over there."` becomes `"I just saw her over there."` or `"I just saw him over there."` depending on the gender of the player character.

`[name]` - the PC's first name. 

`[rival]` - the rival's name.

`[?gang_defeated|A|B]` alternative text based on a storyline progress variable (`gang_defeated` in this example.) A is the result if the variable is 0, B 1, C (if it were there) 2, etc, i.e. in reverse order. Typically, it is just a boolean. If the variable index is out of range, it will be replaced with no text, rather than it being an error.

`[A|B|C]` - random alternatives. E.g. `[Hello!|Hi!|'Sup?]`

`[*Keyword]` - add a keyword to conversation keywords (generally a general information topic that can be asked about.

`[! gang_defeated = true; ]` run some scripting code inside a dialogue tree. NOTE: even though it is client side, make sure that player names can't include arbitrary symbols to avoid injection...