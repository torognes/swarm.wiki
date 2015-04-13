# How to deal with ambiguous nucleotides?

Swarm is designed and optimized to work with four nucleotides: A, C, G, and T (or U). When working with `d= 1`. If your sequences contain ambiguous nucleotides (i.e. anything other than the expected four nucleotides), swarm will exit with an error message.

Users can either arbitrary replace ambiguous nucleotides or completely remove sequences containing ambiguous nucleotides. The latter seems safer. Sequences with ambiguous nucleotides should normally be rare in high-throughput studies. Our experience with Roche 54, llumina HiSeq and Illumina MiSeq confirms that removing these sequences should have no noticeable impact on downstream analyses.

Here is an example of command to drop sequences containing ambiguous nucleotides:
```
awk '{if (/^>/) {a = $0} else {if (/^[ACGT]*$/) {printf "%s\n%s\n", a, $0}}}' in.fas > out.fas
```
assuming your fasta entries are on two lines (one line for the header, one line for the sequence).