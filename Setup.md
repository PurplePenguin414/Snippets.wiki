
1. Do the BookStack steps first: [[BookStack Setup|BookStack-Setup]].
2. Clone the repository.
3. `cp -n .env.example .env`
4. Generate the password hash: `node hash-password.js "yourpassword"`, and put it in `APP_PASSWORD_HASH`. Write the hash and the file in one command rather than copying and pasting, so no stray whitespace sneaks in. Escape `$` as `$$` for Docker Compose.
5. Set `SESSION_SECRET` and the `BOOKSTACK_*` values (see [[Configuration]]).
6. `docker compose up -d --build`, then log in.
