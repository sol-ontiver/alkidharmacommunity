# Alki Dharma Community

Website for the Alki Dharma Community

Built with Next.js 16 (App Router), React, TypeScript, Tailwind CSS, and Markdown content. Produces a fully **static site** (`npm run build` → `out/`) that can be hosted on any web host that serves HTML/CSS/JS.

## Development

```bash
npm run dev      # start the dev server at http://localhost:3000
npm run build    # lint + typecheck + static export into ./out
npm run lint     # run ESLint
```

Upload the contents of `out/` to your web host to publish. Re-run `npm run build` after every content change.

## Editing content

Content lives in Markdown files with YAML frontmatter — no CMS required, just edit and rebuild.

| Content   | Folder             | Frontmatter fields                                   |
| --------- | ------------------ | ---------------------------------------------------- |
| Blog posts | `content/posts/`  | `title`, `date`, `excerpt`, `tags[]`                 |
| Events    | `content/events/` | `title`, `start` (ISO date), `end`?, `location`, `excerpt` |

### Example post

```md
---
title: "Welcome to the Alki Dharma Community"
date: "2026-09-01"
excerpt: "A brief welcome."
tags: ["community", "news", "welcome"]
---

We're glad you're here. This site brings together news, schedules, and information about the Alki Dharma community — a buddhist meditation group in West Seattle.

## What you'll find

- **Blog** — announcements and reflections from the community
- **Events** — upcoming sits, classes, and gatherings

## About the practice

Our doors are open to anyone interested in dharma study, whatever their level of experience. No need to sign up in advance — come as you are.
```

The filename (minus `.md`) becomes the page slug. Dates are ISO strings; events sort by `start` and upcoming events come first.

### Events

Special events are listed on the main page.

#### Example Event

```md
---
title: "An Example Event"
start: "2026-09-22"
end: "2026-09-28"
time: "6:30PM"
location: "~~ SPACE ~~"
excerpt: "A short blurb describing the event"
---

This is an example event used to demonstrate the event entry format. This is the description
text of the event.
```

## Pages

- `/` — landing page with latest events and posts
- `/about`, `/contact` — static info pages (edit `app/about/page.tsx`, `app/contact/page.tsx`)
- `/events` and `/events/[slug]` — event list and details
- `/blog` and `/blog/[slug]` — post list and details
