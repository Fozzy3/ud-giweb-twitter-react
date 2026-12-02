<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Twitter Clone: A Twitter-style front end in React for the GIWEB group"></p>

A Twitter-style web front end in React, made for the GIWEB research group at Universidad Distrital Francisco José de Caldas. It reads and posts short messages through a REST API that a separate backend served. Built by a small team between September and October 2021.

> **Status:** finished in 2021. Kept as an archive; not maintained. The backend it called (`saldatweets.herokuapp.com`) is no longer online, so the feed now loads empty.

## What it does

- Three-column layout like Twitter: side menu, home feed and a search bar.
- Post form with author, a 140-character message and an `@` handle, sent with a POST to `/publications`.
- Feed that loads every publication from the API and shows author, handle, date and text.
- Search box that filters publications by author; the filtered list was not yet shown in the feed.

```mermaid
flowchart LR
  UI["React app (this repo)"] -- "GET / POST /publications" --> API["REST backend on Heroku (not in this repo, offline)"]
```

## Stack

React 17 (Create React App) · Axios · Font Awesome · CSS

## Run it

Untested since 2021.

```bash
npm install
npm start
```

## Structure

```
public/                     HTML shell, favicon, normalize.css
src/
  App.js                    page layout
  components/Home.js        side menu
  components/Noticias.js    post form (POST to the API)
  components/Test.js        feed (GET from the API)
  components/Principal.js   search bar and author filter
  assets/                   Roboto fonts and logo
```

## Credits

Carlos Mora, Nicolas Mayorga and fabian (names from the commit history).
