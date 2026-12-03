# Keep Going

> A quiet, editorial page for the moment you're about to quit.

One dark page, one thought at a time, and a breath. No account, no feed, no streak to break — just a single HTML file you can open when you need it and close when you don't.

**Live page:** open `index.html` in any browser.

## What it does

The page is a short read, not an app. Six chapters fade in as you scroll:

| Chapter | What it holds |
|---|---|
| **Hero** | "you are not done yet." — the whole argument in one line |
| **Diagnosis** | *"Then it becomes a habit you can't afford. Four truths, plainly put."* |
| **Reframe** | The same situation, seen from further out |
| **Breath** | *"One full breath. Then make the call."* |
| **Rule** | A rule to keep, stated once |
| **Company** | *"The greats almost quit, too. Here's what they said instead."* |
| **Final** | *"Close this tab. Go do the thing."* |

Nothing to click, nothing to sign up for, nothing to come back to tomorrow. The page does its job in about ninety seconds.

## Run it

There is no build step and there are no dependencies:

```bash
open index.html          # macOS
```

Or serve it, if you prefer a local URL:

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

## What's inside

The entire site is one file — `index.html`, about 20 KB — with its CSS inline. There is no JavaScript framework, no bundler, no `node_modules`.

| Part | Where |
|---|---|
| Copy (all of it) | `<section>` blocks in `index.html` |
| Visual system | `:root` custom properties at the top of the `<style>` block — `--ink`, `--paper`, and the `--paper-dim` … `--paper-faintest` scale |
| Scroll reveal | `.reveal` plus `.reveal-d1` / `.reveal-d2` classes, for a staggered fade-in |
| Type | Fraunces (display, variable) and JetBrains Mono (labels), loaded from Google Fonts |
| Favicon | An inline SVG data URI — no image files |

## Making it yours

- **Change the words** — edit the `<section>` bodies directly. Nothing is generated.
- **Change the palette** — the six `--paper*` tokens control every muted state on the page; change those and `--ink` / `--paper` and the whole thing re-themes.
- **Drop a chapter** — delete its `<section class="chapter">`. There's no index or router to update.

## Notes

- Everything is client-side and static; there is no analytics, no cookie, no network request except the Google Fonts stylesheet.
- Fonts are the one external dependency. Self-host them if you want the page to work fully offline.

## License

Personal project, shared for reading. The text is mine; the typefaces are under the SIL Open Font License.
