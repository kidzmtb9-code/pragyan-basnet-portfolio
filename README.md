# Pragyan Basnet — Portfolio

Personal portfolio website for **Pragyan Basnet**, a grade 8 student in Kathmandu, Nepal, interested in machine learning and web development.

**Live site:** https://pragyan-basnet-portfolio.vercel.app

## What's inside

- Animated hero and skills section (HTML, CSS, JavaScript, Node.js, React, Tailwind, PHP, Java, MongoDB, MySQL, Express.js, blockchain)
- Projects section linking to other GitHub work
- Feedback & collaboration form backed by Supabase
- Owner login (Supabase Auth) so only the owner can read submitted feedback

## Tech

- HTML, CSS, JavaScript (single `index.html`, no build step)
- Supabase (database + auth) for the feedback form
- Vercel for hosting

## Run locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Notes

The Supabase publishable (anon) key in the client code is public by design — it only allows what the database's Row Level Security policies permit: anyone can send feedback, and only the authenticated owner can read it. No secret keys are stored in this repository.
