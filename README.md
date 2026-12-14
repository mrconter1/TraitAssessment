# Trait Assessment

A web app where you rate your own traits and invite other people to rate you, so you can compare how you see yourself with how others see you.

## How it works

1. On the home page you get (or enter) a personal ID. There are no accounts; the ID is your key.
2. From your page you fill in a self-rating survey.
3. You create invite links and send them to friends, family or colleagues, who fill in the same survey about you.
4. A results page that compares self and peer ratings was planned but is not built (the route shows a placeholder).

The questions and answer alternatives live in `scripts/data/questions.json` and `scripts/data/alternatives.json`.

## Status

Unfinished prototype from 2024. The backend is Netlify Functions on top of FaunaDB, and Fauna has since shut down its service, so the app does not run as-is without moving the functions to another database.

## How to run (as built)

Requires Node.js, the Netlify CLI and a FaunaDB secret in the `DB_KEY` environment variable.

```bash
npm install
node scripts/initDatabase.js   # creates collections and loads the questions
npm run dev                    # netlify dev: React app plus functions
```

## Layout

- `src/` - React app (Create React App, React Router, Tailwind)
- `functions/` - Netlify Functions: users, surveys, invites, responses
- `utils/faunaClient.js` - shared database client
- `scripts/initDatabase.js` - database setup and seed data
