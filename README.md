# 🎬 IMDB-Clone

A modern, feature-rich IMDb-inspired web application for browsing movies and TV shows, built with **React**, **TypeScript**, and **Vite**.

🔗 **Live Demo:** [imdb-frontend-lovat.vercel.app](https://imdb-frontend-lovat.vercel.app)  
🔗 **GitHub Repository:** [Reallyishan009/IMDB-Clone](https://github.com/Reallyishan009/IMDB-Clone)

---

## 📌 Features

- 🔍 **Search Movies & TV Shows** – Real-time search using the TMDB API.
- 📝 **Detailed Info** – View ratings, overviews, trailers, casts, and crew.
- 📌 **Watchlist** – Add or remove titles from your personal watchlist.
- 💾 **Local Storage Persistence** – Keep watchlists even after refreshing.
- 📱 **Responsive Design** – Optimized for desktop, tablet, and mobile.
- ⚡ **Fast Development** – Hot Module Replacement (HMR) using Vite.
- 🎨 **Modern UI** – Styled with Shadcn UI components + custom CSS.

---

## 🛠️ Tech Stack

- **Frontend:** React, TypeScript, Vite
- **UI:** shadcn/ui, Tailwind CSS 3
- **State Management:** Redux Toolkit
- **API:** [TMDB API](https://www.themoviedb.org/documentation/api)
- **Deployment:** Vercel

---

## 🚀 Run locally

Needs Node.js 18+ and a free [TMDB API key](https://www.themoviedb.org/settings/api).

```bash
cd client
npm install
echo "VITE_TMDB_API_KEY=your_key_here" > .env
npm run dev
```

Pages: Home, Movies, Movie details (trailer, cast, crew), Watchlist (Redux Toolkit, saved to `localStorage`).

## 📦 Deployment

This project is configured for deployment on **Vercel**.  
Push to your GitHub repository and connect it to Vercel for automatic builds.

---

