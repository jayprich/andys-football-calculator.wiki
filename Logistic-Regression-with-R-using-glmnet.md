Andy's football calculator

31/12/2017
"I play on a Monday evening with other dads from the school.  It is casual rather than a league – we form two teams from whoever turns up.

I have calculated a pairwise correlation, to see which pairs of players are the most effective i.e. if those two players play together, how likely are they to win.

What the manager has asked, is there a way using these correlations to pick the most even (fairest) sides, given the players that turn up. (ideally to stop him getting grief that he has biased the team selection in his favour).

So we have, say 30 players in the squad, 12 turn-up on a Monday evening, what is the most even 6-a-side match we can have?"
 - Andy

31/12/2017
"There are probably some unknown pairs but in terms of a handicapping system it should be feasible - albeit a lot of potential combinations to consider.
Traditionally taking turns to pick was good enough wasn't it?"
 - James

01/01/2018
"The guy that organises it all usually picks the teams and we do tend to have quite close matches.
However it is a bit of pfaff for him and he does get grief from players who end up on the losing team.
Sometimes he delegates the team selection to someone else (often me!) and they tend to hate having to do the selection."
 - Andy

02/01/2018
"The typical model for fitting pairwise correlations like these to observed data is "Logistic regression" .. the same as least-squares but using a probability model linked to hidden variables with correlated gaussian distributions.
Suppose then, a vector **v** being 0's for Team A and 1's for team B ..
Then modelled probability of winning is related to **v**<sup>T</sup>A**v** - (1-**v**)<sup>T</sup>A(1-**v**) where 1 is the vector of all 1's
 .. i.e. to a-priori minimise bias we want to assign players so that approaches zero
Unfortunately I don't know of a neat way to compute balanced subsets, in fact in most cases there are several combinations that get pretty close.
The simple \`take turns choosing\` idea is quick (a so called "greedy algorithm" .. step-wise best moves) but has no guarantees to be fair and ( looking at the attached ) it often gives far from optimal results in the general case.
If we assume players in your group are of comparable strength .. i.e. diagonal elements of A are quite near "1 average player" value.
Heuristically I'd expect covariances (off-diagonals) to be mostly near zero and in the range +0.5 to -0.25 because the combined strength of two players should not exceed that of three players nor be below 1.5 players.
The attached spreadsheet shows all possible combinations splitting 12 people between two teams of 6.
It seems picking the "lowest difference" is probably not what you want as this can tend to be a contest of arbitrarily weakened teams.
So for my spreadsheet I've shown the strength of "weakest team" ... in theory this could be mixed in as part of the "objective" .. like a tie-breaker.
Anyway, here is some made up matrix and the consequent "fairest 10" combinations .. the devil will be on setting up and maintaining the player weights and correlations*!
  ( * trying to regress this assumed model to the actual win/lose stats you've observed so far would tell us quite a bit )"
 - James