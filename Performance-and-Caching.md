
This app was built for a handful of snippets and then hit a real scale problem at roughly 140 to 200 of them.

# What went wrong

The first design fetched full detail for every page, all at once, on every page load. That caused connection timeouts, and then tripped BookStack's own API rate limiter (HTTP 429).

# What fixed it

1. **Batched requests**: five at a time with a short pause between batches, instead of hundreds at once.
2. **Retry with backoff** on a 429, honoring BookStack's `Retry-After` header.
3. **A server-side in-memory cache of the snippet list**, updated surgically on every add, edit and delete. Your own changes appear instantly, and the list does not need a full re-fetch (about 40 seconds) after every edit, which wholesale invalidation would have forced.

Each fix was verified against a mock BookStack server, including a timing test that proved the 429 retry really happened.

# Cold start

After a restart the cache is empty, so the first load is slow with a large library. Later loads are instant.
