
Do this before starting the app.

1. In BookStack, create a **book** named "Snippets".
2. Find the book's numeric ID. It appears in the book's URL, or in the JSON returned by `GET /api/books`.
3. Create an **API token** for your BookStack user (profile, then API Tokens, then Create Token). You get a Token ID and a Token Secret. The secret is shown once, so save it straight into your password manager.
4. Put the book ID and the two token values in `.env`.

The app needs a user whose role is allowed to use the API and to create, edit and delete pages in that book.
