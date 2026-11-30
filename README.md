# IMDB Clone

**Browse popular, top-rated and upcoming movies, search them, watch trailers, and keep a watchlist, all from TMDB's data.**

IMDB Clone is a front-end-only movie browser. It has no server and no accounts. It calls The Movie Database (TMDB) API straight from the browser, shows posters, ratings, overviews, details and trailers, and keeps your watchlist in the browser's `localStorage`. It began as a scaffold generated with Lovable (the leftover `client/README.md` and the `lovable-tagger` plugin say so) and was then built out with Redux Toolkit and the TMDB service.

Live demo: https://imdb-frontend-lovat.vercel.app

It is a small portfolio project: 7 commits, no tests, and a TMDB key that has to be supplied by whoever runs it.

## Status at a glance

Every number below comes from a real run on 2026-11-30, in this repository.

| What | Result |
|---|---|
| Build | `npm run build` in `client` succeeds: JS 422.8 kB (137.4 kB gzipped), CSS 63.3 kB (11.3 kB gzipped) |
| Lint | `npm run lint` in `client`: 10 problems (3 errors, 7 warnings) |
| Tests | none |
| Code | about 6,800 lines of TypeScript, TSX and CSS in 94 tracked files; about 50 of the files are the generated shadcn/ui components |
| Pages | Home, Movies, Movie details, Watchlist, Not found |
| Data | TMDB v3 over axios; nothing is stored on a server |
| Deployed | Vercel (link above) |

## Who it is for

Someone who wants a clean movie browser and a personal "to watch" list without signing up. It is also a worked example of React with Redux Toolkit async thunks over a public API.

## What you can do

- **Browse** popular, top-rated and latest movies on the Home page, with a hero banner for the top title.
- **Search** movies by title (TMDB search) on the Movies page, with a Load more button.
- **Open a movie** for its overview, runtime, genres, tagline, details and its YouTube trailer.
- **Keep a watchlist.** Add or remove a title from a card or from the details page. The list is written to `localStorage` under `imdb-watchlist`, so it survives a refresh and stays on that browser.
- **Use it on a phone,** with a responsive layout and a mobile menu.

## Architecture

```
React 18 + TypeScript + Vite 5   ->   TMDB API (api.themoviedb.org/3)
Redux Toolkit (movies, watchlist)     browser localStorage (watchlist)
Tailwind 3 + shadcn/ui
```

| Path | What it holds |
|---|---|
| `client/src/pages` | `Home`, `Movies`, `MovieDetails`, `Watchlist`, `NotFound`, an `Index` redirect and an unused `ProfileSection.jsx` |
| `client/src/components` | `HeroSection`, `MovieCard`, `MovieGrid`, `Navbar`, `Layout`, `LoadingSpinner`, and `ui/` (shadcn/ui) |
| `client/src/services/tmdbApi.ts` | Popular, top rated, now playing, upcoming, details, videos, search, genres, similar and recommended calls (the pages use popular, top rated, latest, details, videos and search) |
| `client/src/store` | `moviesSlice` (async thunks) and `watchlistSlice` (with `localStorage`) |
| `client/vite.config.ts` | Dev server on port 8080, `@` alias, the Lovable tagger in development |

## Run it locally

Requires Node 18 or newer and a free [TMDB API key](https://www.themoviedb.org/settings/api).

```bash
cd client
npm install
echo "VITE_TMDB_API_KEY=your_key_here" > .env
npm run dev          # http://localhost:8080
npm run build        # production build to dist/
```

The key is read from `import.meta.env.VITE_TMDB_API_KEY` in `src/services/tmdbApi.ts`. A key in a front-end app ships to the browser, so use a TMDB key you can rotate. Never commit the `.env` file (it is ignored).

## Verify it yourself

| Command | What it does |
|---|---|
| `cd client && npm run build` | Production build (succeeds) |
| `cd client && npm run lint` | ESLint (3 errors, 7 warnings today) |

There are no unit or browser tests, so search, the detail page and the watchlist are not checked by a script. No check here calls the real TMDB API.

## Honest limits

- **No tests.**
- **The TMDB key is exposed to the browser** by design, because there is no back end.
- **The watchlist is per browser.** It is not synced and is lost if site data is cleared. There is no sign-in.
- **`ProfileSection.jsx` is dead code** that imports `@clerk/clerk-react`, which is not installed and not used anywhere.
- **Leftovers from the generator:** `client/README.md` is the Lovable template, there is a `bun.lockb` beside `package-lock.json`, and there are two Vite configs (`vite.config.js` and `vite.config.ts`).
- **A real `.env` with a key was committed earlier** and has been removed from git history; rotate that TMDB key if you have not.
- **Large bundle for what it does** (about 423 kB), because many shadcn/ui components ship unused.

## What is left to do

1. Add tests for the TMDB service, the thunks and the watchlist reducer.
2. Delete `ProfileSection.jsx`, the duplicate Vite config and the unused UI components, and replace `client/README.md`.
3. Fix the lint errors.
4. Add real accounts and a server-side watchlist if sync across devices is wanted.
5. Add paging and genre filters to the Movies page.

## How AI was used

The project began as a Lovable scaffold, a generator that writes code with AI. The remaining commits carry no assistant trailers, so no further claim is made.

## License

No license file is in the repository yet. All rights are reserved by default until one is added.
