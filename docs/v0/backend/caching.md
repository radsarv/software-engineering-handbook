# Caching

A cache trades freshness and complexity for speed. Most caching bugs show data that is wrong, stale or belongs to someone else, so every cache needs a reason, an owner and a plan for invalidation. `backend.caching.layers` ([settings](../settings.md#caching)) lists the layers a project uses.

## CACHE-01 — Cache only with a measured reason

**Applies when:** adding a cache · **Enforcement:** review · **Check:** the change names the measured problem the cache solves and the freshness the requirement allows.

Add a cache to fix a measured problem: a slow or expensive read, a rate-limited or costly dependency, or load the source cannot handle. First check whether a better query, an index or less data would fix it. Record what is cached, why, and how stale it may be; "it might be faster" is not a reason ([GEN-10](../shared/working-principles.md#gen-10--fit-the-solution-to-the-problem-neither-over-engineered-nor-over-simplified)).

## CACHE-02 — Choose the layer deliberately

**Applies when:** deciding where to cache · **Enforcement:** review · **Check:** the layer matches the data's sharing and consistency needs.

| Layer | Good for | Watch out for |
| --- | --- | --- |
| `http`: caching headers, browsers, proxies and content delivery networks | Public or per-user responses that change rarely; static files | Personal responses cached publicly; stale content after a release |
| `in-process`: memory inside each application instance | Small, rarely changing data such as reference lists | Each instance has its own copy; invalidation must reach all of them |
| `distributed`: a shared cache server | Data shared by all instances; sessions; rate-limit counters | A network call per read; one more system to run and secure |

Use the pattern that fits: **cache-aside** (the code reads the cache, falls back to the source and fills the cache; the usual default), read-through, write-through, or write-behind (writes are delayed, so data can be lost; use only with a decision record).

## CACHE-03 — Give every entry a scoped, versioned key and an expiry

**Applies when:** writing to a cache · **Enforcement:** review + test · **Check:** keys include every input that changes the value, a version and the tenant or user scope; every entry expires.

Build keys from everything that changes the result: the identifiers, the user's or tenant's scope, the language, the permissions where they change the result, and a version that changes when the cached shape changes. Forgetting the scope serves one user's data to another. Every entry has a time to live that matches the allowed staleness; nothing lives forever.

## CACHE-04 — Invalidate on change, as part of the write

**Applies when:** code changes data that may be cached · **Enforcement:** review + test · **Check:** each write lists the keys it evicts or updates, and tests show a read after a write sees the change where the requirement says it must.

For each cached value, know which writes change it, and evict or update those keys in the same code path, after the write is committed. When several instances keep in-process caches, broadcast invalidations or keep the expiry short. When exact freshness matters for a use (balances, stock, permissions), read from the source instead.

## CACHE-05 — Never cache what must not leak

**Applies when:** caching any response or object · **Enforcement:** review · **Check:** no secrets are cached; personal data is cached only as the privacy requirements allow, and never in shared caches without the user's scope.

Do not cache secrets, tokens or one-time codes. Cache personal data only where the privacy requirements allow it, with a short expiry, and never in a public or shared cache without the user's scope in the key. Mark personal HTTP responses as private or not cacheable, and check that error responses are not cached as if they were valid results.

## CACHE-06 — Protect the source when the cache misses

**Applies when:** a popular entry expires, or many requests ask for missing data · **Enforcement:** review · **Check:** concurrent misses for the same key cause one load; expiries are spread; cache size is bounded.

When a popular entry expires, many requests may hit the source at once (a stampede). Let one request rebuild the entry while others wait or use the old value, refresh popular entries before they expire, and add random variation to expiries so entries do not expire together. Cache "not found" results briefly so repeated requests for missing data do not reach the source. Bound the cache's size and choose an eviction policy.

## CACHE-07 — Work without the cache, and watch it

**Applies when:** the system uses any cache · **Enforcement:** test + tool · **Check:** tests pass with the cache disabled or empty; hit rate, latency, size and evictions are monitored.

A cache is never the only copy of data, and the system keeps working, more slowly, when the cache is empty, cold after a deployment, or unavailable; a cache failure is logged, not shown to users. Run the tests with the cache on and off, and test expiry and invalidation. Monitor hit rate, latency, size and evictions, and alert on sudden changes: a falling hit rate often means a key bug.

## CACHE-08 — Normalize Persian text in the cache and in cache lookups

**Applies when:** `backend.persianText.normalization` is not `none`, and Persian text is written to a cache, used in a cache key or searched in a cache · **Enforcement:** test · **Check:** a value written straight to the cache is found by a phrase typed with Arabic letters or Persian digits, and both spellings use the same entry.

A cache compares text byte by byte, so it misses the same Persian variants a database does. Apply the function of [DATA-06](data-and-persistence.md#data-06--normalize-persian-text-the-same-way-when-storing-and-searching) in the code that writes to and reads from the cache. Do not assume the value was already normalized: text from an API, a file or a message may reach the cache without passing through the database.

| | `stored-text` | `search-key` |
| --- | --- | --- |
| Cached value | The normalized text | The text as entered, with its search key in a separate field |
| Text in a cache key | The normalized phrase | The search key of the phrase |
| Searching cached entries | Compare the normalized phrase with the text | Compare the key of the phrase with the key field |

- **Find one entry by text.** Build the cache key from the normalized text, together with the scope and version of [CACHE-03](#cache-03--give-every-entry-a-scoped-versioned-key-and-an-expiry). Different values can share one search key, so such an entry holds a list of matches, not a single one.
- **Search inside a small set.** Load the whole set, such as a list of cities, into one entry with the keys already computed, and filter it in memory. Normalize the phrase once per search, not once per item.
- **Search inside a large set.** Use the cache server's own search index on the normalized field, if it has one, or search the database. Do not scan all keys of a shared cache server.
- **Know whether the set is complete.** A cache that holds only some rows cannot prove that nothing matches. On a miss, search the source.
- **Evict by the old and the new text.** When a name changes, the entries found by its previous text are stale too ([CACHE-04](#cache-04--invalidate-on-change-as-part-of-the-write)).
- **Change the key version** when the mapping, `backend.persianText.normalization` or `backend.persianText.digits` changes, and after the backfill of existing rows, so entries written the old way are no longer read.
- **Keep personal data out of keys.** Keys appear in logs and monitoring tools. When the text is a person's name or address, use a keyed hash of the normalized text for exact lookups ([CACHE-05](#cache-05--never-cache-what-must-not-leak)).

Data written directly to the cache still needs a source it can be rebuilt from ([CACHE-07](#cache-07--work-without-the-cache-and-watch-it)).
