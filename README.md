# Cimascope

A multi-page movie and television discovery web application built with **React**, **Redux Toolkit**, and **CSS Modules**, integrating the **TMDB API** for catalog data and a custom **Node.js `json-server`** backend hosted on **Back4App**.

Live Demo: [cimascope.vercel.app](https://cimascope.vercel.app)

---

## Key Features

- **Multi-Page Discovery**: Browse movies and TV shows across dedicated views with structured navigation.
- **TMDB Integration**: Fetches live catalog metadata, ratings, release details, and media assets from the TMDB API.
- **Predictable State Management**: Centralized store and slices powered by Redux Toolkit for catalog states and user interactions.
- **Scoped Styling**: Component-level styling via CSS Modules to prevent style collisions across pages.
- **Custom Mock / Persistent API**: Backed by a Node.js `json-server` service deployed on Back4App.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Front-End** | React, Redux Toolkit, CSS Modules |
| **External API** | TMDB API |
| **Backend / Hosting** | Node.js, `json-server` (Back4App), Vercel |

---

## Project Structure

```text
cimascope/
├── public/
├── src/
│   ├── app/            # Redux store configuration
│   ├── components/     # Reusable UI components & CSS Modules
│   ├── features/       # Slices & domain logic
│   ├── pages/          # Route views
│   ├── services/       # TMDB & backend API clients
│   └── App.jsx
├── index.html
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** (LTS recommended) and `npm`
- A **TMDB API** key / read access token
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
VITE_API_BASE_URL=your_json_server_backend_url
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