# Ethical Warrior

A browser-based prototype for managing people, departments and project assignments. The frontend uses HTML, CSS and JavaScript with the Supabase JavaScript client. There is no build step.

## Explore the interface

From a local copy of the repository, use Python 3 to serve the static files on your computer.

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open [the welcome page](http://127.0.0.1:8000/) to see the login and registration paths. Serving the pages locally still loads a configured remote backend. Use a separate development project before submitting forms or editing records.

## What connects to what

- [Authentication](js/auth.js) handles sign-up, login and profile lookup.
- [Projects](js/projects.js) reads departments, projects and membership records.
- [Chat](js/chat.js) reads profiles and messages.
- [Configuration](js/config.js) initializes the browser client. Only a publishable key belongs in client-side code.

## Current gaps

The repository has no database migrations or reproducible access policies. A fresh Supabase project needs both before authenticated flows can be tested. Notifications and settings are placeholders. The next useful addition is a schema with fictional seed records and role-based access tests.
