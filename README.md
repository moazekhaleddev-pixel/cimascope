# Cimascope

A multi-page movie and television discovery web application built with **React**, **Redux Toolkit**, and **CSS Modules**, integrating the **TMDB API** for catalog data, a **Gemini-powered AI Assistant** for recommendations and discovery queries, and a custom **Node.js `json-server`** backend hosted on **Back4App**.

Live Demo: https://cimascope-psi.vercel.app/

---

## Key Features

- **Multi-Page Discovery**: Browse movies and TV shows across dedicated views with structured navigation.
- **AI Assistant**: Conversational movie and TV assistant powered by Gemini to help with personalized recommendations, mood/genre prompts, synopsis explanations, and watchlist ideas.
- **TMDB Integration**: Fetches live catalog metadata, ratings, release details, and media assets from the TMDB API.
- **Predictable State Management**: Centralized store and slices powered by Redux Toolkit for catalog states, AI chat state, and user interactions.
- **Scoped Styling**: Component-level styling via CSS Modules to prevent style collisions across pages.
- **Custom Mock / Persistent API**: Backed by a Node.js `json-server` service deployed on Back4App.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-End** | React, Redux Toolkit, CSS Modules |
| **AI & External APIs** | Gemini API (AI Assistant), TMDB API |
| **Backend / Hosting** | Node.js, `json-server` (Back4App), Vercel |

---

## Project Structure

```text
cimascope/
├── public/
├── src/
│   ├── app/            # Redux store configuration
│   ├── components/     # Reusable UI components & CSS Modules
│   ├── features/       # Slices, AI assistant & domain logic
│   ├── pages/          # Route views
│   ├── services/       # TMDB, Gemini & backend API clients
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
- Access to the `json-server` endpoint (or run a local instance)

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

- Movie and TV metadata is provided by TMDB; ensure API usage complies with TMDB attribution guidelines.
- Keep API keys and environment files out of version control.

---

## Role & Author

- **Role**: Tech Lead (collaborative movie catalog web project)
- **Author**: **Moaz Khaled** — Junior Front-End Developer  
  GitHub: [moazkhaleddev-pixel](https://github.com/moazkhaleddev-pixel)