# Real Estate AI Guide

An interactive, single-file guide that teaches real estate agents how to
build an AI "brain" document and put AI to work across four core functions
of their business. Built and branded for Hello Brain
(gethellobrain.com).

**Live:** https://implement-ai-guide.vercel.app
**Also reachable at:** gethellobrain.com/guides/real-estate — this is a
Vercel rewrite proxy configured in the separate `hello-brain` repo, not a
copy of the files. The source of truth is this repo; see "Repo consolidation"
below.

## What this actually is

One file, `public/index.html`, with all HTML, CSS, and JS inline. No
framework, no bundler, no npm install step. `package.json` only documents the
project — there is nothing in it to actually build.

Static assets only; no backend, no database, no API calls. The one piece of
client-side state is `localStorage`, used to autosave what a visitor types
into the fillable templates in "Build Your Own" (currently hidden — see
below) between visits.

## Current structure

The page is organized into "Parts," rendered top to bottom. **Visible today:**

| Section | Anchor | Content |
|---|---|---|
| Foundation Set-Up *(unnumbered)* | `#foundation` | Why/how to build a personal AI "brain" document first; two options (write-your-own prompt, or use Hello Brain's guided tool) |
| Part 1 — The 4-Phase Framework | `#framework` | Pick a task → map the workflow → build the prompt → use & automate it |
| Part 2 — Real Estate Functions | `#functions-top` | 4 expandable function cards (Marketing, Lead Management, Client Communication, Prospecting), each with a Level 1 and Level 2 copy-paste prompt |
| Part 3 — Connect Your Tools | `#connect` | What integrations/plugins/add-ons do, common ones for real estate, how to add them in Claude/ChatGPT/etc. |

**Hidden but preserved in source** (wrapped in
`<!-- Hidden section: Name ... End hidden section: Name -->` HTML comments,
with the matching JS DOM-wiring also commented out so nothing throws at
runtime): **Save Your Prompt**, **Build Your Own** (the fillable workflow/prompt
templates), and **Download All Prompts** (markdown export). These were
deliberately hidden from the live page in past sessions but are fully intact
and reversible — search the file for `Hidden section:` to find and restore
any of them. Do not assume they don't exist just because they're not on the
page; check the source before concluding a feature is "missing."

The header nav (`<nav class="toc">`) only links to currently-visible
sections and must be updated by hand any time a section's visibility
changes — it is not generated.

## Design system

Hello Brain branding: warm cream background (`#FAF7F2`), terracotta/rust
accent, DM Serif Display for headings, system sans-serif for body text, a
lightbulb mark in the header. Full light/dark mode support via CSS custom
properties.

**The rust accent has two deliberate tiers — do not collapse them:**
`--primary` (`#C4623A`, bright) is only safe for large text, icons, and
borders (≥3:1 contrast). `--primary-strong` (`#A8502E`, darker) is required
for small text (≥4.5:1). `--btn-bg`/`--btn-bg-hover` are separate,
theme-invariant tokens used only for solid button fills with white text, since
dark mode's lighter `--primary` fails white-text contrast as a button
background. This was set up deliberately after a full WCAG 2.1 AA audit —
if a new element needs a rust color, match it to the right tier rather than
guessing.

The page has been explicitly audited and built to maintain: a single `<h1>`
with no heading-level skips, `aria-expanded`/`aria-controls` on the
expandable cards, `role="navigation"` on both nav elements, a visible
skip-to-content link, real keyboard operability (verified with actual
`Tab` keypresses, not just `.focus()` calls — see note in `CLAUDE.md`), and
contrast-checked color tokens in both themes. Preserve all of this when
making changes.

## Developing locally

```bash
cd public
python3 -m http.server 8000
# open http://localhost:8000/index.html
```

That's it — no install step. Edit `index.html` directly, reload the browser.

## Testing before you commit

There is **no automated test suite** in this repo (no Jest/Vitest/test
files). Before pushing a change to `public/index.html`:

1. Extract and syntax-check the inline script:
   ```bash
   python3 -c "
   import re
   content = open('public/index.html').read()
   m = re.search(r'<script>(.*)</script>', content, re.S)
   open('/tmp/check.js','w').write(m.group(1))
   "
   node --check /tmp/check.js
   ```
2. Load the page and confirm zero console errors.
3. Confirm heading hierarchy is still one `<h1>` with no level-skips.
4. Confirm every remaining nav link (`.toc a`, `.fn-nav a`) resolves to a
   real element — the most common regression here is a dead link left
   behind after hiding or renumbering a section.
5. Check color contrast against the token tiers above if you touched any
   text color.
6. Confirm no horizontal overflow at 375px width and at 200% text zoom.
7. Confirm keyboard Tab/Shift+Tab reaches every interactive element with a
   visible focus outline.

`CLAUDE.md` in this repo has the full, detailed version of this checklist
plus a running list of gotchas from past work on this file (hidden-section
patterns, divider placement, the Part-renumbering sweep, etc.) — read it
before making structural changes, regardless of which AI tool or editor
you're using.

## Deploying

```bash
git add -A
git commit -m "..."
git push origin main
```

Vercel is connected to this GitHub repo and auto-deploys every push to
`main` — no manual deploy step, no `vercel.json` build config beyond
`{ "outputDirectory": "public" }`. Deploys typically finish in 5–20 seconds;
verify against the live URL above, not just localhost, before considering a
change done.

## Repo consolidation (planned, not yet executed)

There is a standing, user-approved-to-plan-but-not-yet-executed plan to
merge this repo into `github.com/feaths/hello-brain` at
`public/guides/real-estate/index.html`, preserving full git history via
`git filter-repo`. Until that happens:

- Keep `public/index.html` at exactly that path — the planned merge command
  targets it literally.
- Keep commits atomic and clearly scoped — this history becomes permanent
  inside hello-brain once merged.
- Keep the file fully self-contained (no external JS/CSS, no build step) —
  that's what makes the eventual merge a simple drop-in rather than a
  rewrite.

Full command sequence and rationale are in `CLAUDE.md`.

## Author

Heather Hill — heatherhill.co

## License

MIT
