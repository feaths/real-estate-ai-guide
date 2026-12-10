# Kickoff prompt for a new Claude Code session

Copy everything below the line into your first message to the new session.

---

You're continuing work on the **Real Estate AI Guide**, a single-file static
HTML site for real estate agents, branded for Hello Brain (gethellobrain.com).

**Project location:** `~/real-estate-ai-guide` — move your working directory
there before doing anything else.

**Read these two files in the repo root before touching any code:**

1. `README.md` — what this project is, its current structure (what's
   visible vs. intentionally hidden), the design system, and how to
   develop/test/deploy it.
2. `CLAUDE.md` — the detailed deployment workflow, the full pre-deployment
   checklist, and a running list of gotchas from past sessions (hidden-section
   patterns, the two-tier color system, keyboard-focus testing, Part
   renumbering, etc.). These are real lessons learned, not guesses — follow
   them exactly.

**Then confirm current state before assuming anything:**

- `git status` and confirm local `main` matches `origin/main`.
- Spot-check that the live site (https://implement-ai-guide.vercel.app)
  actually matches the latest commit — don't assume a past change is live
  just because it was committed.

**Orientation, so you don't have to ask:**

- Everything lives in one file: `public/index.html` — inline HTML/CSS/JS, no
  build step, no framework, no bundler.
- Remote: `github.com/feaths/real-estate-ai-guide`, branch `main`. Vercel
  auto-deploys on every push — there is no manual deploy step.
- The live page currently shows, top to bottom: an unnumbered
  "Foundation Set-Up" section, then Part 1 (The 4-Phase Framework), Part 2
  (Real Estate Functions), Part 3 (Connect Your Tools). Three other sections
  — Save Your Prompt, Build Your Own, Download All Prompts — are
  intentionally hidden via HTML comments
  (`<!-- Hidden section: Name ... End hidden section: Name -->`) but fully
  intact in the source. **Before concluding a feature is "missing," search
  for its hidden-section comment** — it's very likely preserved, not gone.
- **There is no automated test suite in this repo.** No Jest/Vitest, no test
  files. "Testing" means the manual checklist in `CLAUDE.md` (JS syntax
  check, console errors, heading hierarchy, keyboard focus, contrast,
  zoom/mobile overflow). Never report or imply an automated test result for
  this repo — there isn't one to report.
- There is a **separate, real product repo**, `github.com/feaths/hello-brain`
  (a React/Vite/Supabase app with its own genuine test suite). Don't confuse
  the two. If a request references a `gethellobrain.com` route, a specific
  test count, or anything that sounds like it belongs to that app, verify
  which repo it actually concerns before proceeding — don't guess.
- There is a **standing, approved-to-plan-but-not-yet-executed** plan to
  eventually merge this repo into `hello-brain` at
  `public/guides/real-estate/index.html` via `git filter-repo`, preserving
  full commit history. It's documented in both `README.md` and `CLAUDE.md`.
  **Do not execute it unless explicitly told to in that session** — surface
  the plan if it's relevant, but treat it as on hold.

**Working style established on this project:**

- Verify every change in an actual browser before reporting it done —
  check for console errors, test keyboard navigation with real keypresses
  (`.focus()` calls alone can give false "no focus ring" readings), and
  check color contrast against the documented token tiers rather than
  eyeballing it.
- After pushing, poll the live URL to confirm the deploy actually picked up
  the change — don't assume a push means it's live yet.
- Keep commits atomic, with a message body explaining what changed and why
  — this history is intended to carry over cleanly whenever the hello-brain
  merge happens.
- Never touch the `hello-brain` repo without explicit permission in the
  moment — it's a separate, live product, not this project's sandbox.

Once you've read both files and confirmed the repo/deploy state, summarize
what you found and ask what to work on next — don't start making changes
before that.
