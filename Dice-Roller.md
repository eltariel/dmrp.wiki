# The Dice Roller

The bot rolls dice based on a dice roll command wrapped in double square brackets, e.g. `[[3d20]]`. It'll respond to these commands in any channel which it can see.

## What can I roll?
### Regular dice
`[[(n)d(f)!(e)>(s)+(c)]]`
* (n) is the number of dice to roll; make it bigger than 0.
* (f) is the number of faces on the dice; it must be bigger than 1.
* (e) is the explode threshold - dice greater than or equal to this will "explode" (roll again). This is optional - leave it off and it'll use the number of faces instead.
* (s) is the success threshold - instead of using the sum of the faces, the result is the count of dice greater than the threshold. This is optional - leave it off and dice that roll the highest value are counted.
* (c) is a constant to add to the result.

Note that !(e), >(s), and +(c) are optional, but the ones that exist must be specified in that order.

Examples:
* `[[1d2]]` is basically a coin flip.
* `[[1d1]]` kind of doesn't make sense, and the bot will tell you off.
* `[[300d2906]]` will work even though it's silly.
* `[[1d6!3]]` will keep rerolling a single d6 while it's greater than 3.
* `[[2d20!]]` will roll two d20s, and rerolling them while the result is 20.
* `[[2d8>]]` will roll two d8s and count the number of 8's, giving the possible results of 0, 1, or 2.
* `[[2d8>2+7]]` will roll two d8s and count the number greater than 2, then add 7 to the result to give 7, 8, or 9.
* `[[2d8!3>2+2]]` will keep rolling 2 d8s while they're at least 3, counting the rolls greater than 2, and adding 2 to the count.

### Fudge dice
`[[(n)df+(c)]]`
