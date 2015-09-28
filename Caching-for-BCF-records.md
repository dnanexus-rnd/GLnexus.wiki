When performing range queries, we have multiple threads reading the same DB bucket. Each thread parses the bucket data in memory, and scans through it. The parsing could be done once, if we cached the BCF records. Doing so requires a thread-aware cache. The cache contains elements, where each element is an entire bucket of parsed BCF records. It is designed for read-only data, and 10^4 -- 10^5 elements in memory at once.

                      Bucket key
    LRU list head -> |___| -> |___| -> |___| -> |___| -> ... -> |-
                       |
                       |
                      \|/ 
                     Vector of BCF records

The main operation supported by the cache is `get`, which returns a shared pointer to a bucket. A rough sketch of the implementation is:

1. Check if the bucket is in memory. If so, hand a `std::shared_ptr` pointer to the caller. These pointers are thread safe, and work internally with atomic counters. This allows sharing them between multiple threads, in _read-only_ fashion.

2. Otherwise, take a lock on the bucket, and read it from the DB using the calling thread. Evict the LRU element from the cache (if short on space), insert into the LRU list, and return a shared pointer to the caller.

### Assumptions and notes
1. A major simplifying assumption is that the bucket data never changes.

2. Multiple threads can be used to read different DB buckets concurrently. 

3. We assume a moderate amount of threads (<= 100), and a moderate amount of elements (<= 10000)

### Locks required 
1. Global mutex protecting the LRU list. This should be a short list, so contention should be low.
2. Mutex per bucket, used to protect it while reading from disk.