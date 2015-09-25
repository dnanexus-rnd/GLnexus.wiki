When performing range queries, we have multiple threads reading the same DB bucket. Each thread parses the bucket data in memory, and scans through it. The parsing could be done once, if we cached the BCF records. Doing so requires a thread-aware cache, described here. 

The cache contains elements, where each element is an entire bucket. It is designed for read-only data, for a small to moderate number of elements.

    LRU list head -> |___| -> |___| -> |___| -> |___| -> ... -> |-
                       |
                       |
                      \|/ 
                     Bucket data parsed into in-memory vector of BCF records

The main operation supported by the cache is `get`, which returns a shared pointer to a bucket. A rough sketch of the `get` implementation is:

1. Check if the bucket is in memory. If so, hand a `std::shared_ptr` pointer to the caller. These pointers are thread safe, and work internally with atomic counters. This allows sharing them between multiple threads, in _read-only_ fashion.

2. Otherwise, take a lock on the bucket, and read it from the DB using the calling thread. 

           