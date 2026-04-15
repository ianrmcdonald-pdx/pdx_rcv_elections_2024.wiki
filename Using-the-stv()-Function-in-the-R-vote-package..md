How does stv() work:

stv() is one of several functions in the R **vote** package that reproduce some exotic voting systems, including ranked choice voting.  "STV" stands for "single transferable vote", a flavor of ranked choice voting used for proportional representation.  Other systems in the vote package include Condorcet voting and approval voting.  The FairVote.org website has good explainer [here](https://fairvote.org/proportional-ranked-choice-voting-vs-sequential-ranked-choice-voting/).  

You'll find the package documentation here, and a helpful article describing the package with some toy examples [from the University of Nebraska-Lincoln website](https://digitalcommons.unl.edu/cgi/viewcontent.cgi?article=1067&context=r-journal).

As you have seen, the essential idea with an RCV election is:

1.  Voters rank some number of preferences from a list of candidates.  In the case of Portland, voters can rank any number between 1 and 6 candidates.

2.  We count the number of first place ballots.  Any candidate that exceeds a threshold wins a seat. The threshold is determined by the number of seats awarded.

3.  In the simplest case of a single winner, the threshold is 50% + 1 votes.  If someone gets that percentage of first place votes, we have a winner.  None of the other rankings matter.

4.  If no one meets the threshold, we identify the candidate with the smallest number of first place votes.  That candidate is eliminated. We examine the ballots for the eliminated candidate.  The second ranking of those ballots are added to the total for those candidates.

5.  We repeat the process, going down the rankings for eliminated candidates, until someone crosses the threshold.

6.  For races with multiple winners, things gets a little more complicated.  The threshold for victory is:  1 / (seats + 1).  Since Portland City Council races have three winners, the threshold is 25% of all voters (plus one vote).  Candidates who exceed the threshold are elected.  We then take the number of ballots exceeding the threshold, and allocate them to other candidates ranked below the winner's ranking.  The reallocation formula is complicated, but the goal is simple: ensure that every candidate still in the running can receive ballots where they are ranked.

The hope is that the system gives more voters some representation, even if they don't constitute a majority of the electorate.  The Mitch Green example illustrates the idea:  some District 4 voters might have wanted him elected, even if most of them didn't.  But did the new system make his election possible?  

We'll say more about the stv() output going forward, but the essential are:  a) stv creates an object with usable contents stored in a list, and b) the best function usable on an stv() object is "summary", which generates a data table that gives you round-by-round counts of candidate vote totals.
