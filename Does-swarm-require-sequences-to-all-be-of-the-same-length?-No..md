swarm does not require reads to be of the same length. However, you will obtain better results if your reads are **homologous**, i.e. covering the same region contained between a forward and a reverse primer. That homologous region can vary in length from one taxonomic clade to another, swarm doesn't care.

Now, if your reads do not reach your reverse primer, you can choose to truncate your reads to an arbitrary length. That's not ideal, but you should still get good results from swarm. When truncating, swarm will overestimate the cost of insertion-deletion events. For example:
```
initial reads:
ACGTACGTA
ACGTAACGTA

truncate to:
ACGTACGTA
ACGTAACGT

alignment:
ACGTA-CGTA
|||||-|||-
ACGTAACGT-
```
You can see in the above example that the cost of the insertion in read 2 is double (one internal gap + one terminal gap). Fortunately, Illumina sequencing produces far less indels than substitutions. So that overestimation problem is minor.

And, no, we will not modify swarm to neglect terminal gaps like other softwares do. Neglecting terminal gaps is similar in spirit to prefix clustering, and it is in my opinion a mistake in most situations (see [my rant on prefix clustering](https://github.com/torognes/swarm/wiki/advantages-of-swarm-over-prefix-clustering)).