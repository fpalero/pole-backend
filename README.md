# pole-backend

CMS backend application built with Strapi. It defines the content types and API consumed by the pole frontend.

## Content types

The API in `src/api/` defines these content types: `about`, `author`, `global`, `level` and `trick`.

## Stack

- Strapi 5 (headless CMS)
- Node.js (>= 18, <= 22) and npm
- SQLite via better-sqlite3 by default
- Docker and Docker Compose files for deployment

## Run locally

```bash
npm install
npm run develop
```

Other scripts:

```bash
npm run build   # build the admin panel
npm run start   # start without auto-reload
```

## Status

Personal project; the content model may change as the frontend evolves.

## Author

Fernando Palero Molina — [fpalero.cc](https://fpalero.cc)
