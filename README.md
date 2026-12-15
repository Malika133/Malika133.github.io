# malika133.github.io

My personal website: resume, a daily learning log, and a scratchpad of short notes and articles about what I'm studying.

**Live site: [malika133.github.io](https://malika133.github.io)**

![Preview of the site](assets/preview.png)

## What's on it

- **Profile:** who I am, with links to GitHub, LeetCode, LinkedIn and my resume.
- **Resume:** my path from BITS Pilani Goa through the MIT Media Lab, Deutsche Bank and Microsoft to Carnegie Mellon, plus publications and CMU coursework.
- **Daily log:** a contribution-style grid and streak counter built from my scratchpad entries.
- **Scratchpad:** short notes and articles on what I'm learning, grouped by day, searchable and filterable by tag.

## How it works

The whole site is one static page. There's no build step, framework or dependency to install.

| File | Purpose |
| --- | --- |
| `index.html` | Layout, styles and scripts (plain HTML, CSS and JavaScript) |
| `data.json` | Profile links and published scratchpad entries |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `assets/` | Images used in this README |

When the page loads, it reads `data.json` and renders the profile, the daily log and the entries. Visitors get a read-only view.

### Writing and publishing entries

I write entries in a private editor version of this page, which has formatting tools, a live preview, tags and auto-saved drafts. To publish, I click **Export for website** there, copy the result, and replace `data.json`:

```bash
pbpaste > data.json && git commit -am "New entries" && git push
```

GitHub Pages redeploys within a minute or two.

### `data.json` format

```json
{
  "profile": {
    "name": "Malika Chhibber",
    "tagline": "One-line intro",
    "github": "Malika133",
    "leetcode": "username",
    "linkedin": "https://www.linkedin.com/in/...",
    "email": "you@example.com",
    "resume": "https://... or resume.pdf"
  },
  "notes": [
    {
      "id": "unique-id",
      "title": "What are AI agents?",
      "body": "Entry text with light Markdown",
      "tags": ["ai", "agents"],
      "kind": "note",
      "created": 1797239114703,
      "updated": 1797239114703,
      "day": "2026-12-14"
    }
  ]
}
```

- `kind` is `"note"` for a quick note or `"article"` for a longer piece.
- `created` and `updated` are timestamps in milliseconds, and `day` is the local date the entry belongs to.
- Entry bodies support a small Markdown subset: `**bold**`, `*italic*`, `` `code` ``, fenced code blocks, lists, `#` headings, `>` quotes and `[links](https://...)`.
- All text is escaped before it's shown, so nothing in `data.json` can inject HTML or scripts into the page.

## Run it locally

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). Opening `index.html` straight from Finder won't load `data.json`, because browsers block file fetches from `file://` pages.

## Deploy

The site is served by GitHub Pages from the root of the `main` branch (**Settings → Pages → Deploy from a branch**). Every push to `main` publishes the latest version.

## Built with

- Plain HTML, CSS and JavaScript
- [Sora](https://fonts.google.com/specimen/Sora) and [Inter](https://fonts.google.com/specimen/Inter) from Google Fonts
- A hand-drawn SVG illustration with light animation, switched off when the visitor's system asks for reduced motion
- Responsive layout that works on phones, plus light and dark mode
- Designed and built with Claude

## Contact

[LinkedIn](https://www.linkedin.com/in/malika13/) · [GitHub](https://github.com/Malika133) · [LeetCode](https://leetcode.com/u/malikachhibber333/) · mchhibbe@andrew.cmu.edu
