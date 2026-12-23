# Cimascope

A multi-page movie and television discovery web application built with **React**, **Redux Toolkit**, and **CSS Modules**, integrating the **TMDB API** for catalog data, a **Gemini-powered AI Assistant**, a **simulated Node.js authentication server**, and a **fake backend server** for favorites and watchlists.

Live Demo: [cimascope.vercel.app](https://cimascope.vercel.app)

---

## Key Features

- **Multi-Page Discovery**: Browse movies and TV shows across dedicated views with structured navigation.
- **AI Assistant**: Conversational movie and TV assistant powered by Gemini for recommendations, mood/genre prompts, synopsis explanations, and watchlist ideas.
- **Simulated Auth Flow**: Authentication simulated via a custom Node.js auth server for session and account flows.
- **Favorites & Watchlist**: Persistent user lists backed by a fake server (`json-server` / mock API) for saving favorites and watchlists.
- **TMDB Integration**: Fetches live catalog metadata, ratings, release details, and media assets from the TMDB API.
- **Predictable State Management**: Centralized store and slices powered by Redux Toolkit for catalog states, AI chat state, auth, and user lists.
- **Scoped Styling**: Component-level styling via CSS Modules to prevent style collisions across pages.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-End** | React, Redux Toolkit, CSS Modules |
| **AI & External APIs** | Gemini API (AI Assistant), TMDB API |
| **Simulated / Fake Backend** | Node.js (simulated auth server), Fake server (`json-server` on Back4App) |
| **Hosting** | Vercel |

---

## Project Structure

```text
cimascope/
├── public/
├── src/
│   ├── app/            # Redux store configuration
│   ├── components/     # Reusable UI components & CSS Modules
│   ├── features/       # Slices, AI assistant, auth, favorites & watchlist
│   ├── pages/          # Route views
│   ├── services/       # TMDB, Gemini, auth & fake API clients
│   └── App.jsx
├── index.html
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** (LTS recommended) and `npm`
- A **TMDB API** key / read access token
- A **Gemini API** key for the AI Assistant feature
- Local or hosted instances of the simulated Node.js auth server and the fake favorites/watchlist server

### 1. Clone & Install

```bash
git clone <your-cimascope-repo-url>
cd cimascope
npm install
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
VITE_TMDB_API_KEY=your_tmdb_api_key
VITE_GEMINI_API_KEY=your_gimini_api_key
```

### 3. Run Locally

```bash
npm run dev
```

### 4. Build for Production

```bash
npm run build
npm run preview
```

---

## Notes

- Auth and user lists (favorites & watchlist) use a simulated Node.js auth server and a fake server setup rather than a production database; replace them with a real backend/BaaS before handling real user data.
- Movie and TV metadata is provided by TMDB; ensure API usage complies with TMDB attribution guidelines.
- Keep API keys and environment files out of version control.

---

## Role & Author

- **Role**: Tech Lead (collaborative movie catalog web project)
- **Author**: **Moaz Khaled** — Junior Front-End Developer  
  GitHub: [moazkhaleddev-pixel](https://github.com/moazkhaleddev-pixel)