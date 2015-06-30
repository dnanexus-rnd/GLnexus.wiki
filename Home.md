# GLnexus
**Scalable datastore for genetic variation with on-demand joint genotyping** (GL, genotype likelihood)

*This is an early-stage DNAnexus R&D project we're developing openly. The code doesn't yet do anything useful! The following roadmap should be read in the spirit of "plans are worthless, but planning is insdispensable."*

GLnexus is a new component in data processing pipelines for high-throughput genome sequencing, supporting collection of small genetic variants across millions of whole human genomes. It's a scalable solution for certain data aggregation steps which sit downstream of raw data crunching on short reads, but upstream of statistical analysis tools for refined genotype datasets. These steps, which can be oversimply described as "VCF merging", include:

1. unifying the representation of related sequence variants sampled in the population
1. empirically updating Bayesian priors informing joint genotyping
1. generation of a population-wide joint genotype matrix in a form convenient for statistical analysis

Operationally, GLnexus is a datastore intended for use in a large-scale project engaged in sequencing many samples over months or years. You deposit [gVCF](https://www.broadinstitute.org/gatk/guide/article?id=4017) data for individual samples continuously as they're sequenced, and from time to time extract multi-sample VCF data derived from the samples deposited up to that point. The name GLnexus derives from *genotype likelihoods* being the key intermediate data conveyed in each gVCF. For current users of the GATK, GLnexus can be viewed roughly as a scalable replacement for [CombineGVCFs](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_variantutils_CombineGVCFs.php) and [GenotypeGVCFs](https://www.broadinstitute.org/gatk/gatkdocs/org_broadinstitute_gatk_tools_walkers_variantutils_GenotypeGVCFs.php), although it has numerous additional functions.

[[media/GLnexus-system.png]]

The gVCF and VCF data models are pragmatically useful for now, but may be replaced or augmented in the future, e.g. with [unitig alignments](https://github.com/lh3/fermikit) or [graph abstractions](https://docs.google.com/document/d/1z4oI5kc2uhszFCihH3fIGUWEDCygSjrLWKvyuSryBkw/edit?usp=sharing). More important is that we reframe joint genotyping as an easily-customizable way of rendering a rich corpus of variation data, instead of an epic batch job producing the canonical results.

GLnexus has been motivated by DNAnexus' experience serving our large-scale customers/partners as they contemplate future million-plus genome projects. Given cloud-scale computing resources, the raw data crunching which would occur upstream of GLnexus, embarassingly parallel across samples, looks quite tractable with existing methods (e.g. read mapping and variant calling up to gVCF). Meanwhile, scalable approaches for statistical analysis of genotype datasets, downstream of GLnexus, are being pursued in diverse projects such as [PLINK 2](http://www.gigasciencejournal.com/content/4/1/7), [gqt](https://github.com/ryanlayer/gqt), [bgt](https://github.com/lh3/bgt), and various applications of generic scale-out data warehouses. The challenges covered by GLnexus appear underserved in contrast, and so we've set out to fill this gap.
