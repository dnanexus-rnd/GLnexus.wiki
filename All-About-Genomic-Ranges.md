GLnexus represents genomic ranges using the `range` structure in [types.h](https://github.com/dnanexus-rnd/GLnexus/blob/master/include/types.h). This is essentially a triplet of integers `(rid,beg,end)`, where:

* `rid` is the ID of the reference contig (a zero-based index into the contigs listed in the VCF header)
* `beg` is the beginning coordinate of the range
* `end` is the end coordinate.

The coordinates are **zero-based, half-open**; that is, `beg` is inclusive but `end` is exclusive. Here's an illustrative figure (which uses `lo` and `hi` instead of `beg` and `end`):

![](https://wiki.dnanexus.com/Images/gtable-gri.png)

The length of an interval is `end-beg` with no adding or subtracting 1.

This convention has been thoroughly litigated throughout the history of bioinformatics, and it's best not to question it at this point. But if you must, here's some background reading: [1](http://www.cs.utexas.edu/users/EWD/transcriptions/EWD08xx/EWD831.html) [2](http://transvar.org/6111/interbase.pdf) [3](https://docs.google.com/spreadsheets/d/1gWXkV9I0nDH_CynSrJia1dGrzs0oDZwO9xkjMRoURlw/edit#gid=0) [4](https://github.com/ga4gh/schemas/issues/121) [5](http://genome.ucsc.edu/FAQ/FAQtracks.html#tracks1).

### [g]VCF and `bcf1_t`

Now on to some stuff that *is* questionable. 