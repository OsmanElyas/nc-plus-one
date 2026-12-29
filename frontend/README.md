# NC Plus One frontend

The web app for NC Plus One, built with React, TypeScript and Vite.

## What you can do

- Browse events and open an event's details
- Sign up and log in
- RSVP to an event or cancel your RSVP
- See your events on the "My events" page (needs a login)

## Running it

You need Node 20.19+ or 22.12+, and the backend running (see the [main README](../README.md)).

```sh
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

`VITE_API_BASE_URL` in `.env.local` points the app at the API. The default is `http://localhost:8000`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build for production |
| `npm run lint` | Lint with Oxlint |
| `npm run preview` | Serve the production build locally |

## Layout

- `src/pages` - one component per route
- `src/components` - shared UI such as event cards and the header
- `src/api` - requests to the backend
- `src/auth` - login state, token storage and protected routes
- `src/hooks` - data loading hooks
