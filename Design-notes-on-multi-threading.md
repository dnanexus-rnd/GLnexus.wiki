The overall goal is to allow threads to perform query and import operations concurrently. The data can be thought of as a small amount of metadata, pointing to a large amount of data. The metadata includes sample-sets, samples names, and datasets. A dataset is a file containing one or more samples. A sample contains variant calls for a person (or other organism). A sample-set is a list of samples that a user wishes to work on. It might be all the people in the database, a subset based on Ethnicity (all Europeans, all East Asians, ...), or a subset determined by disease.

To allow concurrency, we create two metadata sets:  
1. _Active Metadata_ (AMD): holds the names of all datasets and samples undergoing import.  
2. _Committed metadata_ (CMD): committed global metadata  


// Phase II: verify metadata and prepare
//  * Use: std::mutex, std::lock_guard
//  * Exclusively lock AMD and MD
//  * Verify that the sample(s) and data set(s) do not already appear.
//  * Add them to AMD.
//  * Release locks
//
// Phase III: bulk insert
//  * Insert bulk data. Batched updates are limited to memory size,
//    and gVCF files could contain gigabytes of compressed data. Therefore,
//    we won't use batched updates.
//  * Also perform sanity checks on the gVCF file. Need to do a roll back, in
//    case of error.
//
// Phase IV: update metadata
//  * Exclusively lock AMD and CMD
//  * Update the metadata in memory, and in the DB.
//    Use a write-batch in the DB to ensure atomicity.
//  * Release locks
//
// Recovery routine:
// Could be trigger by a user canceling a gvcf upload midflight,
// or due to power failure.
//  * Exclusively lock AMD.
//  * Remove from DB all keys that belong to datasets and samples appearing
//    in the AMD.
//  * Remove the new datasets and samples from the AMD.
//  * Release locks
//
// Notes
//   Make the AMD not persistent for now.
//
//
// Database schema
//  dataset -> header
//       for each dataset, there is a header stored
//  sample -> dataset
//       mapping from sample to dataset, each dataset can store multiple samples.
//
