### Reads preprocessing - (Trimmomatic)

#### What do the LEADING, TRAILING and SLIDINGWINDOW options do?

Leading: cut bases with a low quality score from the beginning of a read. Trailing: cut bases with a low quality score from the end of a read. Sliding window: Applies a sliding window and cuts the fragment when the quality score goes below a set threshold.

### Genome Assembly - (CANU)

#### How many contigs do you expect? How many do you obtain?

I expect hopefully 1. I got 720. That the assembly in the original paper was a bit more advanced, using FALCON as well as CANU. 

#### What is the difference between a ‘contig’ and a ‘unitig’?

A unitig is an assembly for which there are no competing choices that can overlap. A contig is a piece of continous sequence.

#### What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a set of contigs in the presumed correct order, not necessarily overlapping.
