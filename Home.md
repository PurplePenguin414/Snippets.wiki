Welcome to the Snippets wiki!
# Snippet Manager

A fast search-and-copy tool for command and code snippets. It has **no database of its own**: every snippet is a page inside a "Snippets" book in BookStack, reached through BookStack's REST API. BookStack's own backups and page history therefore cover your snippets, and you can read them directly in BookStack too.

## Pages

- [[Features]]
- [[Setup]]
- [[BookStack Setup|BookStack-Setup]]
- [[Configuration]]
- [[Performance and Caching|Performance-and-Caching]]
- [[Updating]]
- [[Backups and Data|Backups-and-Data]]
- [[Troubleshooting]]
- [[Design Decisions|Design-Decisions]]
- [[Security]]

## Stack

Node.js, Express, bcrypt and session auth (one shared password), vanilla HTML/CSS/JS, Docker. It talks to BookStack over its public HTTPS URL, so it can run on a different server from BookStack.
