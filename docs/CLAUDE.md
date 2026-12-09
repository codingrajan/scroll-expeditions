# EBC Flythrough — session rules

Every §12 milestone (M0–M8) is closed and three courses are live. Work now arrives as
tickets, not milestones. ARCHITECTURE.md is still the spec and still immutable: never edit
it, never deviate without logging in DEVIATIONS.md.

## Doc map — read only what the ticket needs
- STATUS.md = current state. **Read above `## Archive` only**; the archive is history, grep it.
- PROJECT.yaml = launch checklist, what is waiting on Rajan, blockers.
- ARCHITECTURE.md = immutable spec for EBC + the app. §0's rules are the Hard rules below;
  open a section only when the ticket touches it (§4 design, §5 pins, §8 runtime, §9 budgets).
- ROUTES.md = UTMB course spec · CITY.md = NYC course spec.
- DEVIATIONS.md = append-only log, 1,700+ lines. **Never read it whole**: grep the topic,
  append at the end.
- LAUNCH-*.md, SECURITY-AUDIT.md, docs/archive/ = only when the ticket is about them.

## Every session, in order
1. Read STATUS.md's top section. Name the ticket and say whether it is executor work or [HUMAN].
2. One ticket per branch, `<slug>` off `main`. Avoid stacking; if a branch must stack,
   retarget the child to `main` before the parent merges.
3. Do only that ticket. Verify from `npm run build:all` output, not from dev.
4. If state changed: update STATUS.md's top section (keep its schema; replace stale lines
   rather than adding narrative), DEVIATIONS.md if behaviour or the spec's letter changed,
   PROJECT.yaml if a checklist item or blocker changed. Commit, push, open a PR that lists
   what was verified and what was not.
A session that changes state and ends without a STATUS.md update is a failed session.

## Hard rules (from ARCHITECTURE.md §0 — full text there)
- Pinned deps only (§5). No new deps, no major upgrades, no Tailwind, no React 19.
- No backend, no Docker, no test framework beyond pipeline/06_validate.py (§15.1).
- All tunables in src/config.ts. Design tokens per §4 — zero radius, no soft
  shadows, signal orange #E8562A only on route/markers/CTA.
- [HUMAN] items (copy, grade, pacing, layout and pixel verdicts, anything posted from
  Rajan's accounts): prepare the harness or the screenshot, then STOP and hand off.
- Budget gates (§9.1) are hard: 450 KB gz bundle, 32 MB HIGH payload per course.
- Cloudflare Pages builds `main`, so merging is deploying. Merging is Rajan's call.

## Commands
- Node 20: `source ~/.nvm/nvm.sh && nvm use` · Python: `pipeline/.venv` (see pipeline/README.md)
- dev: `npm run dev` (EBC; `EBC_ROUTE=utmb|nyc` for the others)
- build: `npm run build` (prebuild runs 06_validate.py) · all courses + hub:
  `npm run build:all` → `dist-all/`
- pipeline: run order 01→06, see pipeline/README.md
- live: https://ebc-flythrough.pages.dev (`/`, `/ebc/`, `/utmb/`, `/nyc/`). Branch previews
  sit behind Cloudflare Access; an agent cannot fetch them, so test from `dist-all/` locally.

## Measuring
- Lighthouse: `node scripts/lighthouse.mjs` (live site, 3 runs, medians). `--label name=url`
  twice gives a before/after. Reports and screenshots land in `lighthouse-out/` (gitignored).
- Software-GL or GPU-disabled Chrome gets the no-WebGL2 fallback page. Confirm the 3D scene
  from a screenshot before trusting any audit of a course URL.
- Lighthouse against a local static server is for before/after only; its scores are not
  comparable to the live site's.
- Send command output to a file and print the summary lines. Never print a manifest,
  a built bundle or a full HTML page into the session.

## Model policy
§16.1's per-milestone table is history. Tickets follow the tiering in the global
instructions. If the session's model sits above the ticket's tier, hand the bounded part to
a subagent on the right tier with an exact packet instead of stopping.
