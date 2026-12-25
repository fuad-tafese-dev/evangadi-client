# Evangadi Q&A — Client

This is the React frontend for my Evangadi Q&A platform, a question-and-answer app I built while learning at Evangadi. The backend (Node, Express, and MySQL) lives in a separate repository; this repo is only the part that runs in the browser.

The app uses React Router for pages. There are pages for logging in, signing up, viewing the list of questions on the home page, asking a new question, and opening a single question to read and write answers. A shared header and footer wrap every page, and a user context keeps track of who is logged in so the app can protect pages that need an account.

I learned a lot from this about routing, sharing state with context instead of passing props everywhere, and talking to my own API. The code is not perfect — it was one of my first bigger React apps — but it works as a complete frontend.

## How to run it

You need Node.js, and the backend API running so the app has data to show.

```
npm install
npm start
```

Then open http://localhost:3000 in your browser.

Fuad Tafese — github.com/fuad-tafese-dev
