# CLAUDE.md

Repo conventions and invariants for anyone — human or agent — working on
CodeType. If you're a tool that looks for `AGENTS.md` instead, that file
just points back here; this is the canonical one.

## What this is

A typing trainer that doubles as concept rehearsal. Every lesson holds
several **drills that say the same thing differently** — the same hook at
several call sites, the same utility type in several shapes. The repetition
trains the fingers; the variation is what teaches you when the idea applies.
That is the one idea everything else here serves. A change that makes a
lesson faster to add but flatter to type (e.g. dropping the "several
variants" requirement) is fighting the product, not improving it.

Each lesson then **closes with a capstone**: 15–35 lines of a fictional
codebase in which that concept is doing real work, introduced by a `brief`
shown above the passage. And each run of up to five lessons closes with a
**review** — one project, split into three stages, pulling those concepts
back together. Variation teaches when an idea applies; the capstone and the
review are where you find out you can actually write with it. See
`docs/decisions/0005-capstones-and-reviews.md`.

## Layout

```
src/
  engine/      the typing core — pure, framework-free, heavily tested
  content/     the catalogue: schema plus authored tracks; basics/ holds
                the key tracks and speed/ the speed tests, neither of
                which are catalogue tracks
  store/       localStorage progress and everything derived from it
  routes/      Home, Explore, Basics, Statistics, Drill, Settings, plus the
                full-screen practice surfaces, speed tests and Keyfall
  components/  layout, the typing surface, cards, primitives
  lib/         small framework-free helpers (highlighting, theming, etc.)
design/        canvas sources for screen mockups and theme explorations
docs/          durable decisions (docs/decisions/, ADR-style) and reference
                material — plans live in GitHub issues, not here
```

## Commands

| Command | Does |
| --- | --- |
| `npm run dev` | Vite dev server |
| `npm run build` | Typecheck, production build into `dist/`, copies `THIRD-PARTY-NOTICES.md` in |
| `npm test` | Engine, store and catalogue tests (pure, no browser) |
| `npm run lint` | ESLint |
| `npm run format:check` | Prettier, check-only |
| `npm run check` | Lint, test, build — the gate CI and PRs are held to |

There is no component-level browser testing today (see `docs/HARDENING.md`)
— unit tests are pure functions only. **For anything visual or
interactive, drive it by hand in a real browser rather than trusting the
build.** Every real bug found in this repo so far was found that way, not by
a test.

## Invariants — things that will look like bugs if you don't know they're deliberate

- **Leading indentation is ghosted, never typed.** A drill's passage shows
  its indentation dimmed, but the cell stream (`compileDrill` in
  `src/engine/compile.ts`) never asks you to type it — the caret lands on
  the first real character of a line. A drill authored with a line that
  opens on a space would have nowhere reachable for the caret to land;
  `content.test.ts` enforces this.
- **A wrong character never blocks; a line break always does.** Typing the
  wrong character advances the cursor anyway and records the miss — a typo
  can't stall you, and backspace lets you fix it (the correction shows in
  `correctness`, the original mistake stays in `accuracy`). A line break is
  structural: the wrong key at a line break, or Enter pressed mid-line,
  is recorded as an error but does **not** advance. See `src/engine/session.ts`.
- **The line break is recorded, but it is not a key.** The session ledger
  holds `'\n'` like any other expected character, because that is the honest
  record of what happened at a line break. Every ranking that feeds a keycap
  or a practice session drops it again (`src/engine/keys.ts`): a line break is
  structural, and a generated practice passage made of them is untypable —
  Enter would be both the character being drilled and the key that moves past
  it. The space is kept on the keyboard panels but is not practicable either,
  for the same reason a line cannot open on one.
- **Every line that ends in a line break shows `⏎`, always, not just under
  the caret.** Lines wrap rather than scroll sideways, so the marker is what
  tells you whether the row below needs Enter or is the same line still
  going, and wrapped rows are given a hanging indent to say the same thing a
  second way. It is drawn on every such line rather than only on the one the
  caret has reached because a marker that appears on arrival changes the
  line's width, and on a line that already fills the surface that wraps it
  onto a row of its own — the passage appears to grow a blank line and lose
  it again when Enter is pressed.
- **The caret is never inside the passage's text.** It is one element laid
  over the passage and moved onto the character awaiting input
  (`useCaretPosition` in `src/components/typing/TypingSurface.tsx`).
  Anything placed between two characters, even with no width, can become a
  line-break opportunity in some browser, and a wrapped word then breaks at
  the caret: typed letters jump back up to the row above one keystroke at a
  time. Chromium stopped doing this for an absolutely positioned caret, so
  testing there alone will not catch a regression.
- **Progress has no stored counters.** Everything on Home, Statistics and
  Explore — best WPM, streaks, per-key accuracy, due-for-revisit — is derived
  fresh from `ProgressDocument.sessions` (`src/store/progress.ts`) on every
  read. There is nowhere for a denormalised total to drift out of sync with
  reality, because there's no denormalised total. Don't add one; add a
  derivation.
- **A capstone is not a long variant, and the length rule says so.** The
  10-line cap applies to `kind: 'variant'` drills; a capstone has its own
  budget of 15–35 lines, with a *minimum* precisely so a variant cannot be
  relabelled into one. A review lesson's drills are all capstones — three
  stages of one project, which is how a review stays inside the
  several-ways-of-saying-it rule rather than becoming an exception to it.
- **Reviews are never numbered.** Everywhere lessons are listed, the
  sequence reads `01 02 03 04 05 REVIEW`. A review numbered `06` reads as a
  sixth concept, which is the one thing it is not.
- **A capstone does not repeat its lesson's `concept` above the passage.**
  It has been on screen for every variant of that lesson already, and the
  drill's own `brief` is the more specific thing to read. A review is the
  exception: its `concept` is the only place the whole project is described.
- **The drill screen has two layouts, and the long one only exists from
  `sm` up.** A passage over 12 lines pins the page to the viewport height
  and gives the text a flex-sized scrolling window with the caret kept
  inside it (`isLongPassage` in `src/lib/passage.ts`, read by both ends of
  the flex chain). Below `sm` none of that applies — a phone has no room to
  give up to a shrunken window onto the passage, so it runs full length and
  the page scrolls once.
- **Practice never reaches the speed graphs, and never certifies itself.**
  Every Basics surface saves one `SessionRecord` with `kind: 'practice'` for
  the whole run. `headline()`, `dailySeries()` and `lifetimeLedger()` read
  drills only, so the weak-key ranking moves only when a key is typed well in
  real code. See `docs/decisions/0006-basics-page.md`.
- **Speed tests are measured, not graphed.** A run is a `SessionRecord` with
  `kind: 'test'`, kept off the drill graphs and the key ledger for the same
  reason practice is, and ranked by `speedTestStanding` on its own terms: a
  sprint on its fastest *clean* time, a timed test on wpm. The clock starts
  on the first key, and when it runs out only what was reached counts. Code
  tests draw on the catalogue's own variants, so they are never authored by
  hand. See `docs/decisions/0007-speed-tests.md`.
- **Key tracks are not catalogue tracks.** `src/content/basics/` has its own
  schema and its own test (`basics.test.ts`), and stays out of `TRACKS`. That
  keeps a stage made of nothing but digits out of the corpus frequency table
  the weak-key ranking is weighted by.
- **Every "Keys that need work" list is the same list.** Home, Basics and
  Statistics all read `keysThatNeedWork` (`src/engine/practice/ranking.ts`):
  the practice ranking, cut to keys actually missed. A panel that ranked by
  raw miss rate instead would disagree with the practice button beside it.
  A bar in such a list is drawn from the ranked cost, not the miss rate, so
  the bars and the order agree.
- **Keyfall games are raw records, not a high score.** `ProgressDocument.games`
  holds every finished game, and the high-score table is derived from them, by
  the same no-stored-counters rule as everything else.
- **A modifier is not automatically a shortcut.** `typedCharacter` in
  `src/engine/keys.ts` accepts AltGr, and Alt/Option when it changed the
  character, because that is how a Norwegian layout types `[ ] { }`. Every
  keyboard handler that accepts text goes through it.
- **`event.code`, not just `event.key`, matters for keyboard logic.** This
  codebase is used on non-US keyboards — a Norwegian layout puts `[ ] { }`
  behind AltGr on the digit row, so anything that reasons about "adjacent
  keys" using US-keyboard assumptions will be wrong for a real fraction of
  users.
- **Sizes, letter-spacing and page spacing come from one scale.** The
  `--text-*`, `--tracking-*` and `--spacing-page|grid|section` tokens in
  `src/styles/index.css` are the only values allowed, picked by role
  (label, meta, body, …); buttons come from `BUTTON` in
  `src/components/ui/button.ts`. `src/lib/scale.test.ts` fails on a literal
  `text-[Npx]` or `tracking-[…]`. If nothing fits, add a token and say
  why. See `docs/decisions/0008-type-and-spacing-scale.md`.
  The phone nav is the one exception: it drops the tracking below `sm` so
  five links fit without scrolling.
- **axe-core cannot see contrast on this site.** The page background is a
  layered gradient; axe reports every element's contrast `incomplete`
  rather than pass/fail, which is not the same as passing. Contrast is
  checked with a deterministic unit test over the token table instead — see
  `src/lib/themes.test.ts` and `docs/HARDENING.md`.

## Content rules `content.test.ts` enforces

Anything added to `src/content/tracks/` is checked automatically — read the
tests (`src/content/content.test.ts`) for the exact assertions, but in
summary: globally unique kebab-case ids at every level; every lesson carries
**at least 3 variants** before its capstone; no lesson repeats the same
passage verbatim across its own drills; a variant is **at most 10 lines** and
long enough to be worth typing but short enough to finish in one sitting; no
tabs, no trailing whitespace, no stray blank edges; no line opens with a
space (see the indentation invariant above); every dispatch carries a real
`publishedAt` date and `sourceUrl`.

On top of that, the capstone-and-review cadence is enforced rather than
merely encouraged: every concept lesson ends with **exactly one capstone**,
last in its list, **15–35 lines**, carrying a `brief` and longer than every
variant beside it; every run of concept lessons is closed by a **review**
whose `covers` names exactly that run, in order; **no run exceeds five**; and
a review's drills are all capstones.

Key tracks (`src/content/basics/`) have their own rules, in `basics.test.ts`:
four stages per track in order (reps, patterns, code, load), at least three
passages each, the same whitespace and ten-line rules as a variant, printable
ASCII only, and a minimum **density of the track's own keys** per stage kind,
which rises from code to load and is highest in reps.

## Licensing — this matters for what you write, not just how

Code is MIT. **`src/content/` is CC-BY-SA-4.0** — a different, share-alike
licence, because the catalogue is the commons this project exists to grow
(see `src/content/LICENSE` and `CONTRIBUTING.md`). If you're generating or
editing track content, you're producing CC-BY-SA-4.0 material, not MIT code;
don't treat drill text as interchangeable with the rest of the codebase when
reasoning about reuse or attribution.

## Authoring a track

`.claude/skills/author-track/SKILL.md` has the brief for writing a new track
— read it before generating drills. It exists because early content passes
needed a long hand-written brief each time, and some of them broke the
length rule anyway; the skill is the versioned, improvable version of that
brief.

## The manager chat

Work on this repo is run from one manager chat that delegates everything to
subagents: `.claude/skills/manager/SKILL.md` is its playbook, and
`.claude/agents/` holds the team it calls (planner, implementer,
content-author, reviewer, browser-check), each with its model and effort
set in its frontmatter. If you are a subagent, your brief and your agent
definition are your instructions; don't start subagents of your own.
