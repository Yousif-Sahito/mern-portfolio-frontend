# MERN Portfolio Frontend

React frontend for a personal portfolio and project showcase. It is organized into pages, reusable components, layouts, and routes, with API and socket client modules for communicating with backend services.

## Stack

- React and Vite
- JavaScript and CSS
- API and real-time client modules in `src/api/` and `src/sockets/`

## Run locally

From the repository root:

```sh
npm install
npm run dev
```

Use `npm run build` to create a production bundle and `npm run lint` to run ESLint. Configure the API endpoint and any real-time service URL in the project configuration before connecting this client to a backend.

## Project structure

- `src/pages/` — route-level views
- `src/components/` and `src/layouts/` — reusable UI
- `src/routes/` — route configuration
- `src/api/` and `src/sockets/` — service clients
- `src/store/` — client state
