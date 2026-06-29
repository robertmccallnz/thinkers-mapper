# Thinkers Mapper — The Kiwi Dialectic

A standalone rhizome map of [The Kiwi Dialectic](https://www.kiwidialectic.com) course catalogue. Each thinker is a node; edges show the lineage of the AI Warrior thinkers series.

- **Live:** https://robertmccallnz.github.io/thinkers-mapper/
- **Data source:** [`courses.json`](https://github.com/robertmccallnz/kiwidialecticcalendar-/blob/main/courses.json) in `kiwidialecticcalendar-`
- **Embeddable in Substack** as a Page (paste the iframe block on a Substack Page; for posts, Substack strips iframes — link to the page instead).

## What it does

- Reads the live `courses.json` from the calendar repo (no rebuild needed when a course is added).
- Renders each course as a node positioned on a hand-tuned rhizome layout.
- Click a node → drawer opens with the lessons, the Substack post links, and a "Join the conversation (Substack Chat)" button.
- Filter LIVE / UPCOMING / ALL.
- One-click subscribe to the .ics calendar feed (top toolbar).

## Per-course Substack Chat thread links

Edit `CHAT_THREADS` at the top of `index.html`:

```js
const CHAT_THREADS = {
  "bakunin-mo-aotearoa": "https://www.kiwidialectic.com/chat/<thread-id>",
  // ...
};
```

Get the thread URL by creating a Chat thread inside Substack, then copy its share URL.

## Adding a new course

Don't touch this repo. Add the course to `courses.json` in `kiwidialecticcalendar-`, then add a layout position + short label + quote here:

```js
LAYOUT["new-slug"] = {x: 50, y: 50};
SHORT["new-slug"]  = "Name";
YEARS["new-slug"]  = "1880 – 1940";
QUOTES["new-slug"] = "\"…\"";
```

The repo is automated by `scripts/new_course.py` in the AI Warrior repo — see that script for the full pipeline (courses.json → ICS → AI Warrior tile → social kit → mapper position).

## Embed in Substack Page

```html
<iframe src="https://robertmccallnz.github.io/thinkers-mapper/?embed=1"
        width="100%" height="900" style="border:0;background:#000"></iframe>
```

## License

MIT.
