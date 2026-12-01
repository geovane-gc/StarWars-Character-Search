# Star Wars Character Search 🛸

A small React app to search Star Wars characters and see their details and films, using the public [SWAPI](https://swapi.dev/).

## About

A study/challenge project: it loads the characters from `swapi.dev`, lets you filter them by name as you type, and shows a character's birth year, gender, eye color and the films they appear in. The UI text is in Portuguese.

## Status

**Study project (complete).** The single purpose — search a character and view its details and films — is fully implemented in `src/App.jsx`. `npm run build` succeeds. Last activity: May 2022.

Implemented ✅
- Loads characters from SWAPI `people` pages 1–9 in parallel (`src/App.jsx`, `src/services/api.js`)
- Case-insensitive search by name while typing
- Character detail: name, birth year, gender, eye color
- Films of the selected character (title and release date), with loading spinner
- Back button to return to the list

Known limitations 🚧
- Only the first 9 SWAPI pages are requested (hard-coded loop), so characters on later pages are not listed.
- The films list is appended, not reset, when selecting another character, so previous films can show up again.
- No tests.

## Tech stack

React 18, Vite 2, Tailwind CSS 3, Axios, phosphor-react.

## Getting started

Prerequisites: Node.js and npm. No environment variables are needed.

```bash
git clone https://github.com/geovane-gc/StarWars-Character-Search.git
cd StarWars-Character-Search
npm install
npm run dev       # start the dev server (Vite prints the local URL)
npm run build     # production build in dist/
npm run preview   # serve the production build
```

## Project structure

```
src/
  App.jsx              search, list and detail logic
  components/          Title, Footer
  services/api.js      Axios client for https://swapi.dev/api/
```
