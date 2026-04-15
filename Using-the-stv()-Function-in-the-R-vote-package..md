How does stv() work:

stv() is one of several functions in the R **vote** package that reproduce some exotic voting systems, including ranked choice voting.  "STV" stands for "single transferable vote", a flavor of ranked choice voting used for proportional representation.  Other systems in the vote package include Condorcet voting and approval voting.  The FairVote.org website has good explainer [here](https://fairvote.org/proportional-ranked-choice-voting-vs-sequential-ranked-choice-voting/).  

You'll find the package documentation here, and a helpful article describing the package with some toy examples [from the University of Nebraska-Lincoln website](https://digitalcommons.unl.edu/cgi/viewcontent.cgi?article=1067&context=r-journal).

As you have seen, the essential idea with an RCV election is:

1.  Voters rank some number of preferences from a list of candidates.  In the case of Portland, voters can rank any number between 1 and 6 candidates.

2.  We count the number of first place ballots.  Any candidate that exceeds a threshold wins a seat. The threshold is determined by the number of seats awarded.

In the simplest case of a single winner, the threshold is 50% + 1 votes.  If someone gets that percentage of first place votes, we have a winner.

3.  If no one meets the threshold, we identify the candidate with the smallest number of first place votes.  That candidate is eliminated.  
