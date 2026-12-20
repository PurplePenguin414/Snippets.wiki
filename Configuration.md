
| Setting | Purpose |
|---|---|
| `SESSION_SECRET` | Signs the login cookie |
| `APP_PASSWORD_HASH` | bcrypt hash of the shared password (escape `$` as `$$`) |
| `PORT` | Port the app listens on inside the container |
| `BOOKSTACK_API_URL` | Your BookStack base URL, no trailing slash |
| `BOOKSTACK_TOKEN_ID` | From the BookStack API token |
| `BOOKSTACK_TOKEN_SECRET` | From the BookStack API token |
| `BOOKSTACK_SNIPPETS_BOOK_ID` | Numeric ID of the "Snippets" book |

`.env.example` has comments for each.
