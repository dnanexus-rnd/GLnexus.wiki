This page describes the plan for storing a large number of GVCF files into a key-value store (_KVstore_). The main operation supported by the KVstore is a range query on all the GVCFs. The main idea is to split the GVCF files into genomic ranges, and store the data for each range in a single key.

The initial use case we are targeting involves 10K -- 100K VCFs from sequenced exomes. In the future, we would like to support a million GVCF files, from whole human DNA (not limited to exomes). 

Our initial guess for the genomic range is 30KBp, which provides for 10K buckets. On average, each 30KBp range in the Human genome includes 30 records, however, density is not fixed, resulting in dense and sparse buckets. We would like all buckets to fit into memory, although, fixed ranges might prevent this.

A back of the envelope calculation of RAM for a dense bucket:

1. 200 bytes per record, on average
2. 3000 records, out of a 30KBp range
3. 1M GVCFs

200B x 3000 x 1M = 600GB 
