
See `SECURITY.md` in the repository for how to report a problem.

- Shared password (bcrypt) and session cookie; use HTTPS.
- The BookStack token can create and delete pages. Give it a role limited to the snippets book where you can, and rotate it if exposed.
- Snippets can accumulate commands containing secrets. Do not store passwords or tokens as snippets.
