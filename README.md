**Live:** [Web](https://movieflix-krushi.netlify.app)

# NeonFlix Movie Review App

A modern movie search and review application built with React, Vite, and React Router. Users can search movies, filter by type, view details, and save favorites in a slide-out drawer.

## ✨ Features

- Search movies by title
- Filter results by type (`movie`, `series`, `episode`, or all)
- Browse paginated search results
- View detailed movie information and ratings
- Save/remove favorite movies
- Responsive UI for desktop and mobile

## 🛠️ Tech Stack

- React
- Vite
- React Router DOM
- Tailwind-style utility classes (via custom CSS classes used in the app)
- OMDb API for movie data

## 📦 Prerequisites

Before running the app, make sure you have:

- Node.js installed
- npm or another package manager
- An OMDb API key

## 🚀 Getting Started

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the project root and add your OMDb API key:
   ```env
   VITE_OMDB_API_KEY=your_api_key_here
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## 📁 Project Structure

- `src/` — main application source code
  - `components/` — reusable UI components
  - `App.jsx` — route setup and provider wrapper
  - `MovieContext.jsx` — global state management
- `public/` — static files

## 🎬 How It Works

- The navbar lets users input search text and choose a media type.
- Search results are fetched from the OMDb API.
- Clicking a movie opens its details page.
- Favorites are stored in context and accessible from the drawer.

## 🧪 Available Scripts

- `npm run dev` — starts the local development server
- `npm run build` — builds the app for production
- `npm run preview` — previews the production build
- `npm run lint` — runs ESLint checks

## ⚠️ Notes

- The app depends on the OMDb API, so a valid API key is required for movie searches and details.
- If you see empty results, double-check your API key and the search query.

## 👤 Author

Built as a movie review/search app for learning and portfolio use.
