This page describes the plan for storing a large number of GVCF files into a key-value store (_KVstore_). The main operation supported by the KVstore is a range query on all the GVCFs. The main idea is to split the GVCF files into genomic ranges, and store the data for each range in a single key.

The Regeneron use case involves 10K -- 100K VCFs from sequenced exomes. We would like to allow a million GVCF files, from whole human DNA (not limited to exomes). 

Our initial guess for the genomic range is 30KBp, which provides for 10K buckets. We would like each bucket to fit into memory

