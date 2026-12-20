
# The list loads slowly or times out

See [[Performance and Caching|Performance-and-Caching]]. Make sure you are on a version with batching and caching.

# You see 429 errors

BookStack's rate limiter. The app retries automatically; if it persists, raise the limit in BookStack or reduce how often the list is fetched.

# "Unauthorized" or empty list

Check the token ID and secret, the BookStack URL (no trailing slash), and that the token's user can read the "Snippets" book.

# A deleted snippet is gone from BookStack too

By design. Deleting here deletes the BookStack page. Restore it from BookStack's recycle bin.

# Server shows the wrong `.env.example`

A leftover file from another project can land in the repo when uploading through the GitHub website. Fix the one wrong file rather than re-uploading everything.
