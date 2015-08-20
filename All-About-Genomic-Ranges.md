GLnexus represents genomic ranges using the `range` structure in [types.h](https://github.com/dnanexus-rnd/GLnexus/blob/master/include/types.h). This is essentially a triplet of integers `(rid,beg,end)`, where:

* `rid` is the ID of the reference contig (a zero-based index into the contigs listed in the VCF header)
* `beg` is the beginning coordinate of the range
* `end` is the end coordinate.

The coordinates are **zero-based, half-open**; that is, `beg` is inclusive but `end` is exclusive. Here's an illustrative figure (which uses `lo` and `hi` instead of `beg` and `end`):

![](https://wiki.dnanexus.com/Images/gtable-gri.png)

The size of a range is `end-beg` with no adding or subtracting 1. Note also that the ranges `[x,y)` and `[y,z)` abut but do *not* overlap.

This convention has been thoroughly litigated throughout the history of bioinformatics; here's some background reading for those especially interested: [1](http://www.cs.utexas.edu/users/EWD/transcriptions/EWD08xx/EWD831.html) [2](http://transvar.org/6111/interbase.pdf) [3](https://docs.google.com/spreadsheets/d/1gWXkV9I0nDH_CynSrJia1dGrzs0oDZwO9xkjMRoURlw/edit#gid=0) [4](https://github.com/ga4gh/schemas/issues/121) [5](http://genome.ucsc.edu/FAQ/FAQtracks.html#tracks1).

### [g]VCF

In full and complete spite of that, the text [g]VCF format uses **one-based, closed** intervals, where both the beginning and end coordinates are inclusive. Let us consider this excerpt of a gVCF file:

```
21	10009462	.	T	<NON_REF>	.	.	END=10009463	GT:DP:GQ:MIN_DP:PL	0/0:14:36:13:0,36,540
21	10009464	.	TA	T,<NON_REF>	0.03	.	BaseQRankSum=-2.041;ClippingRankSum=-0.322;DP=12;MLEAC=1,0;MLEAF=0.500,0.00;MQ=31.36;MQ0=0;MQRankSum=-0.752;ReadPosRankSum=0.322	GT:AD:DP:GQ:PL:SB	0/1:10,2,0:12:16:16,0,240,46,246,292:1,9,1,1
21	10009466	.	A	<NON_REF>	.	.	END=10009466	GT:DP:GQ:MIN_DP:PL	0/0:13:0:13:0,0,342
```

Here we have three abutting ranges with sizes 2, 2, 1. In detail:

The first range begins at and includes one-based position 10009462 (the second column), and ends at and includes one-based position 10009463 (the `END` INFO field). This is `GLnexus::range(20,10009461,10009463)` if we assume chromosome 21 has `rid=20`. But why is the reference allele (fourth column) only one base and not two? This is the gVCF convention for records giving reference coverage with no alternate alleles. Only the first reference base is used, to avoid the need to write long stretches of exactly the reference genome into the file.

The second record is a so-called "precise variant". The absence of the END field means we should consider the size of the range to be the length of the reference allele. This second record is `GLnexus::range(10009463,10009465)`.

The third is another gVCF reference record which is only one base, `GLnexus::range(10009466,10009467)`.

The inclusivity of the [g]VCF END field is implied only indirectly by the following statement in the [VCF 4.2 specification](https://samtools.github.io/hts-specs/VCFv4.2.pdf): "For precise variants, END is POS + length of REF allele - 1". Hopefully this will be more explicit in the upcoming [4.3 spec](https://github.com/samtools/hts-specs/blob/VCFv4.3/VCFv4.3.tex).

### `bcf1_t`

:sob: :sob: :sob:
