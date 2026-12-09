# DEVIATIONS

Append-only log: date · spec section · what changed · why. Never delete entries.

## 2026-08-07 · §14 item 4 · §3.1 copy signed off by Rajan — closed
The five waypoint cards, intro and outro ship §3.1's draft **verbatim**, now signed off. §12 M8's
"copy polish" ticket is closed without an edit. `src/data/waypoints.ts` remains the only place this
prose lives, so a later pass is still one file.

## 2026-08-07 · §11 / D-25 · Cloudflare Web Analytics not enabled — shipping without it
D-25 chose CF Web Analytics (cookieless, no banner) and §11 asks for the snippet. Rajan reports the
product cannot be activated on this account for a `*.pages.dev` project.

**Not treated as a blocker, deliberately.** Nothing in the app depends on it: `lib/analytics.ts`
no-ops while `CF_BEACON_TOKEN` is empty and never loads in dev, so the site ships correctly with
analytics simply absent. §11 itself marks the scroll-depth events "v1 optional".

Two routes exist if it becomes available later, and they are mutually exclusive:
1. **Pages auto-injection** — Workers & Pages → the project → Web Analytics → Enable. Cloudflare
   injects its own beacon; `CF_BEACON_TOKEN` must stay **empty** or the page counts twice.
2. **Standalone Web Analytics** — Analytics & Logs → Web Analytics → Add a site → copy the `token`
   out of the snippet into `CF_BEACON_TOKEN`. This path generally wants a Cloudflare *zone*, which
   is why it is unavailable here: §14 item 3 closed with no custom domain, so there is no zone.

That last point is the real explanation and worth keeping: **the analytics gap is a consequence of
the no-domain decision, not a separate problem.** If a domain is ever bought, route 2 opens by
itself. Until then the honest position is that the demo is unmeasured, and traffic has to be judged
from wherever the link was posted.

## 2026-08-06 · §12 M7 · poster harness fixes: `?poster&relief`, `?poster=<p>`, `?fullroute`
Three problems, found by Rajan trying to capture a better OG frame.

**1. `?poster&relief` silently rendered the normal daylight texture.** The `?relief` flag was
read correctly, but the only thing that *acted* on it was `<ReliefToggle>`'s mount effect —
and the toggle lives inside `<Overlay>`, which `?poster` never mounts (poster mode skips
`createScroll()`, so `scroll` stays null and the overlay is never rendered). The same hole
applied to the no-WebGL2 path. `setRelief(flags.relief)` now runs in App, independent of any
UI; the toggle just syncs to it. General lesson: a URL flag whose effect lives in a component
is only as reliable as that component's mounting conditions.

**2. `?poster` could only park at `CONFIG.CAM.posterP`.** Choosing a frame meant editing
config and rebuilding. `?poster=0.28` now parks anywhere — read the number off `?stats`'
progress line while scrolling normally, then park there.

**3. No orange in frame.** D-22's reveal draws only the *travelled* part of the route, which
by construction trails behind a forward-looking camera — so at most poster positions there is
no route line visible at all, which is a poor way to choose a share card for a route
visualisation. `?fullroute` draws all 62 km. Harness-only; the shipped reveal is unchanged.

## 2026-08-06 · §6 · added `src/scene/drivers.ts` — split out of CameraRig.tsx for Fast Refresh
Not in §6's tree. `CameraRig.tsx` exported the `CameraDriver` interface plus both
implementations (`LinearRouteDriver`, `TheatreCameraDriver`) alongside the `CameraRig`
component, and Vite's React plugin refuses to hot-reload a module that mixes components with
runtime values:

    [vite] hmr invalidate /src/scene/CameraRig.tsx
    Could not Fast Refresh ("LinearRouteDriver" export is incompatible)

Dev-only, but not harmless: the fallback is a **full page reload**, which on this app means
re-fetching terrain and re-running phase A on every edit to the camera file — the one file a
camera-tuning session edits most. Moving the drivers to `scene/drivers.ts` leaves
`CameraRig.tsx` exporting only its component. Verified: the same edit now logs
`hmr update /src/scene/CameraRig.tsx`.

Pure code motion — the built bundle is byte-identical (`index-BFmd31p3.js`, 426.49 KB gz),
so production is unaffected. It also makes §8.5.1's seam a real module boundary rather than
a section of a component file, which is what that section describes anyway.

## 2026-08-06 · CORRECTS the entry below · the relief view multiplies the imagery, it does not replace it
The entry below is right that the answer was the accidental early build, and **wrong about what that
build actually did**. Correcting it here rather than editing it, per §15.3.

I had assumed the accidental view was *untextured* terrain in a flat tone, and built that. It is not.
Reading back the code that produced it (`d8b9a29~2`), the broken path was:

```ts
mat.map = tex;                     // the texture stayed attached
mat.color.set(WIRE_COLOR);         // #1c1b17 — §4's ink
mat.wireframe = render.wireframe;  // false, because the flag was never set — the bug
```

`MeshBasicMaterial` multiplies map by colour, so what rendered was **the real baked imagery at about
11% brightness**. Three signals survive that dimming and all three are load-bearing:

- **albedo** — rock, moraine, glacier and snow still differ;
- **D-27's baked hillshade** — a proper per-texel hillshade computed from the DEM in the pipeline,
  which is a far better shading source than anything recoverable at runtime (see the failed
  derivative-normal attempt below: that shaded the *triangulation*, this shades the terrain);
- **the tonal range** — near ground sits at ~11% and reads near-black while distant ground is mixed
  toward `--haze` by §8.3's fog, so the frame runs dark foreground → luminous distance in one
  multiply. That gradient is most of why the image works.

Replacing the texture with a flat mid-grey discards all three at once, and the result collapses to a
single wash — a mid-grey base fogging toward a mid-light haze has no range left to give. Rajan:
*"colours are different, gradient is missing, shades are not good."* All three symptoms, one cause.

Now: `gl_FragColor.rgb *= uReliefTint` before the fog, and nothing else. The ordering is the effect —
dim first, haze after. Hazing first and dimming after would just darken the frame uniformly.

Side benefit worth noting, because it also removes a whole class of bug: the switch is now **one
shared uniform**. Every tile material already reads the same `fogUniforms` object (§9.3), so the
entire scene changes in a single write and no material is touched at all — which is why a tile that
finishes loading mid-view now needs no special handling. Both earlier versions of this view had a
per-material state machine, and both had cold-start bugs in it.

## 2026-08-06 · PARTLY SUPERSEDED (see above) · one flat tone, and nothing else
Supersedes both entries below. Rajan, on the contour/hillshade version: *"I see wires and atmosphere
also has mesh"* — with a screenshot of the accidental early build (deploy 17595304, `?wire`) and
*"this is what I saw in earlier build and was thinking to keep"*.

The final answer is the simplest one available, and it was available from the start: **untextured
terrain in a single flat tone, with §8.3's fog and aerial perspective doing the entire job.** Each
ridge sits at a different distance, so each washes a different amount toward `--haze`, and the range
reads as layered planes receding into air. Nothing else is drawn.

Recorded properly because three separate additions were tried on top of that and every one made it
worse, all for the same reason — **the landform is already fully described by those silhouettes**, so
a second signal competes with the first instead of adding to it:

| tried | why it failed |
|---|---|
| Wireframe | Lines don't occlude. Over 60 km of overlapping ridges the distant ones fill the frame with noise, and "denser" makes it strictly worse. |
| Hillshade from derivative normals | `dFdx/dFdy` gives the *face* normal of a simplified mesh, so it shaded the triangulation rather than the terrain — visible facets, worst on the ring where simplification is heaviest. |
| Contour lines at 100 m | Legible, genuinely cartographic, and still one more thing to read across an image whose entire strength is that there is nothing to read. |
| Wireframe sky dome | Put mesh back into the one part of the frame that was already calm. |

All four are removed, not disabled — `CONFIG.RELIEF` is now two values, `tone` and `maxL0Tiles`, and
the shader branch is one line. The table above is kept so the next session doesn't re-derive any of
them; the code isn't.

The lesson worth carrying: this view's quality came from **subtraction**, and each attempt to improve
it was an addition. The one thing still worth spending on is silhouette *edges* — hence L0 promoted
past §9.1's cap, which buys cleaner ridgelines and adds nothing to read.

## 2026-08-06 · SUPERSEDED (see above) · it is a **relief model** now, and here is why
Rajan, on the wireframe: still not dense enough, and — more usefully — *"why don't we keep that
greyish terrain which was coming up when I used `?wire`... that was much better and clean"*. The
thing he preferred was the **bug**: untextured solid terrain, which is what the broken code path
happened to render. He was right, and it is worth being precise about why, because the failure is
general rather than a matter of taste.

**Wireframe cannot work on this subject.** Lines don't occlude. Over 60 km of overlapping Himalayan
ridges every ridge behind the first one keeps contributing lines, so the frame fills with noise
exactly where the terrain is most interesting — and "denser" makes it strictly worse, because
density is the thing causing the mush. Raising the L0 cap to 14 helped the foreground and made the
middle distance worse. There is no setting of that dial that gets there.

**Renamed to the relief model** (`?relief`, `?wire` kept as an alias; toggle reads RELIEF).
Solid geometry with the baked imagery detached, painted three ways, all in the fog shader so fog and
aerial perspective apply exactly as they do to the real view and both share one sense of depth:

1. **Hypsometric tint** — `--haze` pulled toward `--ink` at 2,400 m, `--paper` at 6,200 m. The band
   deliberately stops well below the 8,800 m massif: mapping the ramp over the whole range spends
   most of it on ground the camera never flies through and compresses the trekking corridor into
   near-identical tones, which is precisely how the first attempt came out — one flat pale mass.
2. **Hillshade** — and this is the part that makes it read. These meshes carry no NORMAL attribute
   at all, because D-10 bakes the light into the texture and one was never needed. But the geometric
   normal can be recovered from the screen-space derivatives of world position:
   `normalize(cross(dFdx(vWorldPos), dFdy(vWorldPos)))`, two instructions. The sun is **D-27's own
   315°/45°**, the same convention as the baked hillshade in the imagery, so the two views are lit
   identically and toggling between them doesn't move the shadows.
3. **Contour lines** at 100 m, with a heavier index line every 5th — standard cartographic practice,
   and §4's "Swisstopo map sheet" direction asking for it out loud. Width is normalised by `fwidth`
   so a line is a constant *screen* width regardless of slope or distance; without that, flat ground
   draws contours kilometres wide and cliffs draw none. They also fade out where they'd exceed about
   one line per pixel, which is the aliasing that made the wireframe unreadable.

The atmosphere lattice survives the rename unchanged and is now doing its job properly: with the
terrain solid again it only ever appears above the skyline, so it reads as *atmosphere* rather than
as more mesh — which is what Rajan asked for originally.

`RELIEF.maxL0Tiles` drops 14 → 8: solid geometry occludes, so a coarse ridge behind a fine one costs
nothing, and the density that the wireframe desperately needed simply isn't required here.

## 2026-08-06 · §4 · device light/dark themes — declared `light`, no dark variant. Rajan's call.
Rajan asked to "keep in mind the light and dark themes of systems and phones it is being opened on".
Two separate things came out of that, and only one of them was a defect.

**The defect: the page was eligible for forced darkening.** Nothing declared a colour scheme, and
Chrome on Android's "Auto dark theme" force-inverts pages that don't say. That filter would have
taken `--paper` (#F2EFE6) to near-black and turned §4's archival survey document into precisely the
dark, low-contrast thing §4 bans — on a phone, which is where most of the traffic will be, and
invisibly to anyone testing on desktop. Fixed with `<meta name="color-scheme" content="light">` plus
`color-scheme: light` on `:root`, which also keeps UA-drawn surfaces (scrollbars, focus rings) on the
specified palette.

**The decision: no dark variant.** Offered as three options; Rajan chose to stop at the fix above.
The reasoning, recorded because it should not be re-litigated every session: §4 is marked LOCKED and
describes an "archival survey document" — bone-paper panels, ink text. A paper dossier does not
invert with the reader's phone setting, and the 3D scene either: §4's world is naturalistic
cold-daylight terrain, fixed by D-10's baked lighting and D-27's baked hillshade, and there is no
"dark" version of daylight to switch to. A dark UI over an unchanged daylight scene would also break
the one thing §4.3 leans on hardest — paper-on-terrain tonal contrast.

So: same palette on every device, and `color-scheme: light` states that deliberately rather than by
omission. If this is ever revisited, the token block in `styles/tokens.css` is the only surface that
changes, and the meta becomes `light dark`.

## 2026-08-06 · wireframe view, round 2 · the cold-start bug, mesh density, and the atmosphere
Three follow-ups from Rajan on the first cut of the wireframe view.

**1. `?wire` opened a solid grey terrain; toggling off and on then gave a correct wireframe.**
A real bug, and the two-different-results symptom names the cause exactly. `makeMaterial()` created
every terrain material with `wireframe: false`, and only the traverse triggered by a *toggle* set the
flag. With `?wire` the toggle fires at mount, when almost nothing has loaded — so nearly every tile
was created afterwards, came up solid, and (because `attach()` did correctly apply the ink line
colour) arrived as a solid ink-grey slab. Toggling later re-ran the traverse over meshes that existed
by then, which is why the second attempt looked right. Materials are now born in the current mode,
and `attach()` sets the flag as well as the colour.

**2. Mesh too sparse.** The LOD that exists to save triangles is precisely the one hiding the subject
in this view, so wireframe raises the L0 cap from `MAX_L0_TILES` (4) to `CONFIG.WIRE.maxL0Tiles`
(14) — near tiles render their 40.5k-triangle mesh instead of L1's 8.3k. §9.1's triangle budget
protects a textured flight at 60 fps; this is a static view the user opted into and can leave
instantly, so it is the right place to spend.

**3. The atmosphere as mesh.** Added `SkyLattice` — a second, denser dome (128×80) just inside
§8.2's gradient dome, drawn as lines. The gradient dome stays behind it, so the sky is still the sky
and the effect reads as the atmosphere being *made of* mesh rather than replaced by a grid. Because
the terrain is itself see-through in this view, the lattice is visible through it, which is correct:
the dome is 180 km out, behind everything.

The colour is the part worth recording. The first attempt drew the lattice in §8.2's own ramp —
deep blue at zenith, pale haze at the horizon — which is the *same ramp as the dome behind it*, so
the lines were invisible by construction. They are now that ramp **inverted**: pale against the dark
zenith, deep blue against the pale horizon. That guarantees contrast across the whole dome without
inventing a colour §4 doesn't already have, and against the terrain's flat ink it gives Rajan's
"different colour gradients so it can differentiate actual terrain from atmosphere" — ground and air
separated by hue and by pattern (irregular triangulation vs regular grid), not just by position.

## 2026-08-06 · §12 M7 · poster and OG image generated from Rajan's capture
Rajan captured `?poster` and committed `public/og/poster.png` (3420×1962). Derived from it:
`poster.jpg` (1920 wide, 108 KB, used near-full-bleed by `ui/Fallback.tsx`) and `og-image.jpg`
(exactly 1200×630 per §10, 67 KB, top-anchored crop so the sky band and the distant massif survive
the 1.743:1 → 1.905:1 reframe). Both were already referenced by `index.html` and `Fallback.tsx`, so
they went live without a code change. The source PNG is kept in the repo so the crop can be redone
without a re-capture.

**Noted, not actioned:** as a share card this frame is weak — it is close to a wall of white snow,
with no route line, no recognisable Everest silhouette and no wordmark, so a LinkedIn unfurl will
read as a near-blank rectangle. A stronger source frame would be a beat where the orange route is in
shot against dark rock — §3's S5 ridge panorama (p≈0.28) or the S11 EBC orbit (p≈0.88) are the two
obvious candidates. That is a taste call and §12 M8 owns it; `?poster` takes a `p` override if
`CONFIG.CAM.posterP` is edited.

## 2026-08-06 · §11 / §14 item 3 · no custom domain — `*.pages.dev` is the production URL
§11 lists the domain as **[HUMAN]**, "buy at M7", with the note that "the app ships fine on
`*.pages.dev` meanwhile". Rajan's decision, 2026-08-06: **keep `ebc-flythrough.pages.dev`.** §14
item 3 is closed, not deferred.

Nothing in the build was provisional on it — `_headers`, the OG/Twitter tags and the canonical URL
already pointed at `*.pages.dev`; the only change is that `index.html`'s comment no longer calls them
placeholders. §12 M7's "custom domain" line is therefore satisfied by a decision rather than a
purchase, and §12 M8's "update the brief's open questions" has one fewer open question.

Worth stating for whoever revisits this: the cost of changing later is one DNS record plus edits to
`index.html`'s canonical/`og:url` and the CF Pages project settings. Nothing is architecturally
coupled to the hostname, so this is reversible at any point.

## 2026-08-06 · §4 / §3 · a scrim behind the intro title, because the first frame is white
Reported by Rajan on the live build: the title stack is unreadable — "the text above and below it
is hidden because the background is also white due to mountains."

Correct, and it is a gap in the spec rather than a bug in the build. §4.3 gives on-scene text
`text-shadow: 0 1px 8px rgba(10,14,18,.55)`, which is sized for legibility over *terrain* — and §3's
intro beat is S1, a high hold over the Lukla valley, where the frame is mostly snow and sky. Near-
white type (`--scene-ink` #EDEFF2) over near-white snow is roughly 1.2:1; no drop shadow rescues that.

Added `.intro-scrim`: a flat `--ink` layer at `CONFIG.UI.introScrimOpacity` (0.55) behind the title
stack, which takes the same text to ~4.4:1. It is a scrim over the **3D scene**, not a §4 UI surface
— exactly the same device as §8.8's outro ink veil — so §4's ban on gradients on UI surfaces doesn't
apply, and it is flat ink rather than a gradient regardless.

It fades on the **master timeline** alongside the intro (§8.6), so it costs no React renders and can
never drift out of step with the title. It leads the title out slightly (80% of the intro's fade
duration) so the terrain is clear before the last of the type has gone, rather than the frame sitting
dimmed after the words have left. Verified: opacity 0.55 at p 0.00, fully gone by p 0.06 — §3's intro
beat — so the flight itself is never dimmed.

## 2026-08-06 · NOT IN SPEC · wireframe view toggle, at Rajan's request
Not in ARCHITECTURE.md at all. Added deliberately, flagged here as an addition rather than a
derivation. Requirement as given: "solid mountains change to wireframe on a click of a switch", with
"no changes to camera angles, movement or any other piece".

Implemented at exactly that scope: `render.wireframe` (state/store.ts) flips `material.wireframe` on
the terrain and nothing else. Camera, scroll, pacing, route line, hiker marker, cards, HUD and the
elevation profile are all untouched — verified by screenshot at the same `p`, where only the terrain
changes and the orange route line and marker are pixel-identical.

Three details worth recording:
- **Colour.** In wireframe the material's map is ignored and the lines take `material.color`, which
  is `#ffffff` once a texture attaches — white lines over a white sky are invisible. Wireframe mode
  sets the colour to `--ink` (§4's own ink, so it reads as a survey drawing), and `attach()` respects
  the current mode so a texture landing mid-toggle can't undo it.
- **Zero React commits in the scene.** The flag is mutable, outside zustand, applied by Terrain in
  `useFrame` on a version compare (§8.7) — the same pattern as `quality`. The only React state is the
  button's own label.
- **`--signal` is not used** on the switch. §4 reserves orange for route, markers and CTA; a view
  toggle is none of those, so the "on" state is stated in ink on paper instead.

Also available as `?wire`, so a screen recording can start in wireframe without a visible click.

**One judgement call flagged for Rajan, not decided here:** §13 risk 7 is "the demo reads 'tech demo'
instead of 'product'", and a wireframe switch is a tech-demo affordance by nature. It is genuinely
useful for a *portfolio* reading and for proving to an operator that this is real terrain rather than
a video — but if the piece ever reads as a toy to a buyer, this control is the first thing to hide
behind `?wire` and remove from the chrome. It is one line in `ui/Overlay.tsx`.

## 2026-08-06 · M8 defect (not a spec deviation) · `?autoscroll` from/to measured the wrong range
Reported by Rajan: `?autoscroll=10&from=0.16&to=0.34` "doesn't stop at 34%".

Two separate things, and the first one is the bigger lesson. **The feature was never deployed
anywhere Rajan could reach it** — `from`/`to` exist only on the unmerged M8 branch, so on
`ebc-flythrough.pages.dev` (which serves M6) the parameters are silently ignored and the run does
what M3's `autoScroll` always did: the whole track. A recipe published in STATUS.md that only works
on an unmerged branch is a trap; branch previews are at `<branch>.ebc-flythrough.pages.dev`.

The real bug underneath: `autoScroll` measured `from`/`to` against `document.body.scrollHeight`,
but since M5 the outro is real DOM *after* the 1600vh track (§8.8), so the document is ~900 px taller
than the scrubbable range. `to=0.34` therefore stopped at **p 0.363** — every recipe landing ~7%
late. `from`/`to` are documented as progress 0..1, and progress means §3's `p`, which is the track.
Now measured against `.scroll-track`. Verified: `from=0.16&to=0.34` starts at p 0.20 and holds at
exactly **p 0.340**.

## 2026-08-06 · §12 M8 · `?autoscroll` gained `from`/`to`, for the LinkedIn launch-asset ticket
§12 M8's launch-asset ticket asks for 3 recordings ≤ 30 s each, but `?autoscroll=<seconds>`
(M3) only ever ran the whole 1600vh track top to bottom — most of a legible full flythrough
is well over 30 s, so it couldn't produce a single-beat clip on its own.

`lib/instrument.ts`'s `autoScroll` now takes optional `from`/`to` (progress 0..1, defaulting
to 0/1 — `?autoscroll=20` alone is byte-for-byte the same call it always was, so nothing
upstream needed to change). `lib/quality.ts`'s `debugFlags` parses `?from=`/`?to=`. Verified
by trace (`?autoscroll=4&from=0.5&to=0.6`): scroll fraction moves 0.508 → 0.52 → 0.533 → 0.551
→ 0.564 → 0.577 → 0.59 → 0.6 over the 4 s window and holds there, zero console errors.

## 2026-08-06 · §16 · M7 and M8 run in one session, on sonnet — the deliberate bend, recorded
§16's rule is one milestone per session. `M7-M8-SESSION-PROMPT.md` (committed at the end of
the M6 session) pre-authorized combining M7 and M8 because both are assigned **sonnet** in
§16.1, and instructed this session to log the deviation rather than silently follow it. M7
was finished and its ACs verified *before* M8 started (§0 rule 3) — not interleaved. M8's
"Part 2" itself turned out to be almost entirely [HUMAN] taste calls once M7 landed (grade
tweaks, pacing, copy, launch assets), so the combined session cost little beyond what M7
alone would have: see the M8 entry below for exactly what was and wasn't touched.

## 2026-08-06 · §10 · reduced-motion architecture — chapters, not a CSS-snapped continuation of the track
§10 specifies the destination ("chapter snapping... jump straight to each waypoint's camera
pose... cards render statically") but not the DOM shape, and the M7 brief flagged this as the
one genuinely open design call: "the master timeline drives the cards, so in this mode the
cards must not depend on scrub."

**Decision:** reduced motion replaces the whole scrubbed overlay (`ui/Overlay.tsx`) with
`ui/ReducedOverlay.tsx` — a small, real-DOM document (intro → 5 waypoints → outro, §10's
required reading order) that renders exactly one chapter at a time and advances only on
discrete events (prev/next, the waypoint index, or keyboard — never on scroll position).
Chapters reuse §3's own windows (`lib/chapters.ts` takes the midpoint of each
`CONFIG.UI.WINDOWS` entry) rather than a second set of numbers, so a waypoint's parked camera
pose always matches where the scrubbed camera sits at that same `p`.

Two mechanisms this needed that didn't exist before, both small:
- **`frame.snapToken`** (state/store.ts): bumped on every chapter jump. `CameraRig` compares
  it each frame and, on a change, skips one frame of §8.5's `damp()` smoothing — the pose
  still comes from `frame.progress`, it just lands instead of panning, because the pan is
  exactly the motion §10 asks reduced-motion users not to get. The cut is covered by the
  0.4 s opacity dip §10 specifies, applied directly to `.canvas-layer` via inline style so
  `CONFIG.UI.reducedDipMs`/`reducedDipOpacity` (§0 rule 4) stay the only source of truth for
  both the depth and duration.
- **`WaypointCard`'s `mode="static"`** prop: the scrub-mode card defaults to
  `visibility: hidden` until the Overlay's master-timeline tween reveals it (§4.4). Reduced
  motion never runs that tween, so static mode resets position/visibility to plain flow
  instead — same content markup, no fork.

**Not implemented:** a CSS `scroll-snap-type` track where native scrolling itself drives
chapter boundaries. Considered first (it would make "Lenis disabled (native scroll)" more
literal), but it adds an IntersectionObserver-vs-explicit-jump ambiguity for no real gain —
§10's actual interaction list is button/index-driven, not scroll-position-driven, and the
document-flow design already gives native scroll a genuine job (reading a chapter's own
text on a short viewport, and reaching the real `<Outro/>` below). `ElevationProfile`'s
click/drag-to-seek has no reduced-motion equivalent for the same reason: this mode replaces
it with `ui/ChapterNav.tsx` in the same footprint (`--profile-h`) rather than trying to make
seeking make sense without a continuous position.

Verified end to end (Chrome, `prefers-reduced-motion` emulated, scripted): chapter nav
renders 7 stops (intro + 5 waypoints + outro); three "next" clicks lands on WP3/Tengboche
with its card visible and the label reading `04 / 07`; jumping to the outro dot scrolls the
real `<Outro/>` into view; zero console errors throughout.

## 2026-08-06 · M7 defect (not a spec deviation) · keys 1–5 indexed the wrong waypoint list
Caught in review of the M7 branch, before merge. §10's "1–5 = jump to waypoint" means D-18's five
*story* waypoints — the five that have cards (§8.8), the five the outro counts, the five the reduced
-motion chapter list uses. The scrub-mode binder indexed `getProfile().waypoints` instead, which is
profile.json's **nine** survey points (lukla, phakding, namche, tengboche, dingboche, thukla,
lobuche, gorak_shep, ebc).

Measured before the fix — keys 2–5 all landed on the wrong subject, and two of the five waypoints
were unreachable from the keyboard entirely:

| key | landed on | should be |
|---|---|---|
| 1 | Lukla | Lukla ✅ (index 0 collides) |
| 2 | Phakding | Namche |
| 3 | Namche | Tengboche |
| 4 | Tengboche | Thukla |
| 5 | Dingboche — *which has no card at all* | EBC |

The reduced-motion branch in the same `useEffect` already used `WAYPOINTS` correctly, so the two
modes disagreed about what "waypoint 3" means. Worth noting how it slipped through: the session's
own evidence recorded `"3" (Tengboche) → 4,111px`, and the pixel value is real — but 4,111 px is
p 0.305, which is where the hiker reaches *Namche*. The number was measured and the label was
assumed.

Fixed to index `WAYPOINTS`, and the target is now the **card window's midpoint** rather than the
hiker's arrival distance. Those are deliberately different in §3: Namche is reached at p 0.305 but
its card runs 0.21–0.27, so jumping to arrival would land after the card had already exited. Both
modes now resolve through `CHAPTERS`, so they answer "jump to waypoint N" with the same frame.

Verified after the fix — every key lands on its window midpoint with the right card on screen:
1 → p 0.099 (lukla) · 2 → 0.238 (namche) · 3 → 0.360 (tengboche) · 4 → 0.630 (thukla) ·
5 → 0.895 (ebc).

## 2026-08-06 · §10 · keyboard path, verified — one binder, mode-aware callbacks
`lib/keyboard.ts` binds ↑/↓ (viewport scroll), Home/End and 1–5 (waypoint jump) once,
supplying Lenis-driven callbacks in scrub mode and chapter-index callbacks under reduced
motion, so the mapping lives in exactly one place. Guarded against inputs, buttons and
`[role="slider"]` (the profile itself handles its own Left/Right/Home/End when focused —
see the next entry — so the two never compete for the same keypress).

Verified scripted, scrub mode: `ArrowDown` moved `scrollY` 0→730px; `End` reached 13,500px;
`Home` returned to 0; `3` (Tengboche, the third waypoint) landed at 4,111px — all within a
single 13,500px track. Zero console errors.

## 2026-08-06 · §10 · ElevationProfile becomes a real `role="slider"` (closes the M5 note)
M5 left this as `role="group"` on purpose — "a slider that can't be focused or driven by
arrow keys is worse than none" — and named M7 as where it should become a real control if it
could be done properly. Now: `tabIndex`, `aria-orientation="horizontal"`,
`aria-valuemin`/`aria-valuemax` (static) and a live `aria-valuenow`/`aria-valuetext` written
the same way the marker already is (a direct DOM write inside the existing `subscribeFrame`
callback, §8.7 — no new render path). Left/Right nudge by `ARROW_STEP_M` (1000 m); Home/End
jump to the ends. Bound on the profile element itself, not `window`, so it never contends
with the global ↑/↓ above.

## 2026-08-06 · §4 · M7 defect (not a spec deviation) · the CTA fails WCAG AA contrast
Lighthouse's accessibility audit (`color-contrast`, a11y score 0.95/1 before this fix) flagged
`.cta`: signal-orange background (`#E8562A`) with `--paper` text (`#F2EFE6`) measures
**3.15:1**, under the 4.5:1 AA needs for text this size (11px mono). `--ink` (`#1C1B17`) on
the same background measures **4.76:1** and passes. Changed `.cta`'s text color from
`var(--paper)` to `var(--ink)` — the nearest already-locked token (§0 rule 2), not a new
color. Lighthouse a11y after: **1.0/1 (100)**.

## 2026-08-06 · §6 · added `public/favicon.svg`
Not in §6's tree, and not asked for anywhere in §4/§10. Added because Chrome's automatic
`/favicon.ico` request 404s otherwise, which shows up as a real console error — failing the
M7 verification protocol's "zero console errors on load" self-check and Lighthouse's
best-practices `errors-in-console` audit. Built from §4's own tokens rather than inventing a
mark: an ink square with one signal-orange dot, the same motif as the hiker marker. No new
color, no new shape language.

## 2026-08-06 · §11 (D-25) · CF Web Analytics custom-event scroll-depth beacon: not implemented
§11 asks for an *optional* scroll-depth beacon (25/50/75/100) "via `navigator.sendBeacon` to
CF analytics custom events." Checked Cloudflare's public docs this session: the free Web
Analytics beacon (`beacon.min.js`, what D-25 actually specifies) has no documented JS API for
custom events — that capability belongs to a different product (Zaraz), and D-29 rules out
standing up a Worker just to receive a beacon. Rather than ship a `sendBeacon` call to an
endpoint that doesn't exist (which would fail silently and look implemented when it isn't),
the base page-view beacon is wired (`lib/analytics.ts`, `mountAnalytics()`, gated on a
`CF_BEACON_TOKEN` placeholder — [HUMAN], Rajan's CF Pages dashboard token) and the optional
scroll-depth piece is left undone. Revisit if Rajan wants real custom events — the lever is
Cloudflare Zaraz or a Workers Analytics Engine binding, both a bigger addition than 20 lines.

## 2026-08-06 · §11 · canonical/OG URLs are provisional, pointing at *.pages.dev
§11's domain purchase is [HUMAN] and still open (§14 item 3) — `index.html`'s `canonical`,
`og:url` and `og:image`/`twitter:image` all point at `ebc-flythrough.pages.dev` for now, with
a comment marking where to update them the day the real domain goes live. Not blocking: §11
itself says "the app ships fine on `*.pages.dev` meanwhile."

## 2026-08-06 · §12 M7 · poster/OG capture harness (`?poster`), and why it's still [HUMAN]
Added `?poster` (`lib/quality.ts`'s `debugFlags`): parks the camera at
`CONFIG.CAM.posterP` (0.36 — the midpoint of `WINDOWS.tengboche`, §3's "first
Everest/Lhotse/Ama Dablam panorama" beat, which is also the frame §10 names for the poster)
via one `snapFrame` call, and hides every UI element (HUD, cards, profile/chapter-nav,
outro). Headless Chrome here has no GPU (software GL — M3 through M6 all hit this; a single
HIGH-tier frame took up to 6.8 s to render in M6's testing), so a screenshot taken in this
environment would ship a materially worse image than the real thing. `public/og/README.md`
has the exact capture steps for Rajan. `ui/Fallback.tsx` and `index.html`'s OG tags already
point at `public/og/poster.jpg` / `og-image.jpg` and will pick the files up the moment they
land — no code change needed at that point.

## 2026-08-06 · §8.6 / §12 M6 · syncTouch stays false — the decision, recorded
§12 M6's AC requires the iOS `syncTouch` decision to be written down either way, and §8.6 says
"iOS check at M6: if rubber-banding artifacts, set `syncTouch: true` and retest".

**Decision: unchanged at `syncTouch: false`,** which is §8.6's specified default. Rajan reviewed the
M6 preview on an iPhone 17 after the tier fix above and signed it off; no rubber-banding or scroll
artifacts were reported. §13's pre-mortem argument for the default also stands — native touch
scrolling is what keeps the piece from feeling scroll-jacked, and `syncTouch: true` routes touch
through Lenis' own interpolation, which is the thing that produces the artifact it is meant to fix
as often as it cures it. Revisit only against a specific reported artifact, and retest per §8.6.

**Scope of the sign-off, stated plainly:** iPhone 17 only. §9.4 step 3 also asks for a Pixel-6a-class
Android and a two-gen-old iPhone; Rajan owns neither, and buying hardware for one measurement is not
a good trade. So §12 M6's "all §9.1 budgets green on Pixel-6a-class" is **not verified by measurement**
and is not claimed. What stands behind it instead: the boot heuristic still routes weak Androids to
LOW (that path is unchanged and is where `deviceMemory` actually works), §9.2's governor exists
precisely to walk an unknown device down from evidence, and every §9.1 budget except fps was measured
under 4x CPU throttle at 1.6 Mbps. The residual risk is thermal throttling over a long dwell on a
mid-range Android, which is §13 risk 6 and already has the governor as its mitigation. If a real
Android ever contradicts this, the tier system is the lever and nothing structural has to change.

## 2026-08-06 · §9.2 (boot heuristic) · on iOS the MED branch was unreachable — every iPhone booted LOW
**Found on the M6 device pass, by Rajan, on an iPhone 17: "the terrain looks pixelated."** It is the
first finding from real hardware and it invalidated the heuristic outright.

§9.2's rule is "LOW if `deviceMemory` ≤ 4, or mobile and `hardwareConcurrency` ≤ 6; MED if mobile else
HIGH". Both halves are broken on iOS, and both fail silently:

- **Safari has never implemented `deviceMemory`**, so `(nav.deviceMemory ?? 8) <= 4` can never fire —
  the fallback of 8 makes it permanently false.
- **`hardwareConcurrency` counts efficiency cores**, so every iPhone ever built reports ≤ 6. An
  iPhone 17 reports the same number as a 2016 handset.

So `mobile && hardwareConcurrency <= 6` is *always true* on iOS, `mobile ? 'MED'` is dead code, and
every iPhone booted at the floor of the ladder. What that means visually is not subtle:

| | LOW (what iPhones got) | MED (what they get now) |
|---|---|---|
| DPR | 1, against a devicePixelRatio of 3 | 1.5 |
| Tile texture | 512 px over an 8 km tile = **15.6 m/texel** | 2048 px = **3.91 m/texel** |
| Ring texture | 1024 px | 4096 px |
| L0 geometry | off | on |

A 4x coarser texture is the dominant term, and it is exactly what "pixelated" describes.

Fix: apply the core-count proxy only where it discriminates — Android, which also reports
`deviceMemory` — and let iOS boot MED, with §9.2's PerformanceMonitor walking it down from evidence.
That is what the governor is *for*: start on a defensible guess and measure, rather than assume the
worst about hardware that no longer exists. iPad-class Safari on desktop UA is caught via
`maxTouchPoints`. Verified under an emulated iPhone user-agent: `MED · dpr 1.5 · l0 on · tex hi`,
where the same build previously reported `LOW · dpr 1 · l0 off · tex lo`.

**Consequence worth stating:** MED uses 'hi' textures per §8.9, so an iPhone now streams the 26.59 MB
payload rather than the 7.54 MB one. §9.1 budgets ≤ 16 MB for "mid-range mobile", which is the LOW
row — weak Androids still get it. Phase A is what gates interactivity and is unchanged (measured
1,667 ms at 4x CPU on 1.6 Mbps), and M6's progress-directed prefetch means the rest streams behind
the scroll rather than up front. If a real cellular test says otherwise, the lever is
`PREFETCH_AHEAD`, not the tier.

## 2026-08-06 · §9.3 (anisotropy) · MED gets 4, not 1
§9.3 gives anisotropy 4 on HIGH and 1 on LOW and says nothing about MED, which had been deriving the
LOW value. That is the wrong derivation, for the reason already documented in the M3 entry below: at
grazing angles mip selection follows the elongated axis and picks a blurry level almost regardless of
camera distance, which is the single biggest factor in how soft this camera's ground reads. MED
renders 'hi' textures, so filtering them at anisotropy 1 throws away most of what they carry.

Set to §9.3's own HIGH value of 4. It matters now because the entry above puts every iPhone on MED.

## 2026-08-06 · §9.2 · the three tiers are waypoints on a five-rung ladder, not the ladder
§9.2 says two things that cannot both be literal. It names three tiers, and it describes
degradation as an ordered sequence: "DPR changes first, then L0→L1, then texture tier on next
tile loads". Stepping HIGH→MED is purely a DPR change and fits; stepping MED→LOW would change
DPR, L0 *and* textures in a single jump — three concessions at once, in no order, and a
visible cliff at the exact moment the device is already in trouble.

`lib/quality.ts` therefore holds a five-rung ladder — dpr 2 → dpr 1.5 → dpr 1 → L0 off →
tex lo — where each step concedes exactly one thing in §9.2's stated order, and HIGH / MED /
LOW are rungs 0 / 1 / 4 on it. `tierForIndex` maps back to the named tier for sessionStorage
and the readout, so nothing outside the governor has to know the ladder exists.

The governor (`scene/QualityGovernor.tsx`) lives *inside* `<Canvas>` and steps DPR through
R3F's own `setDpr`, so a tier change costs zero React commits outside the canvas — §8.7's
rule holds even while the device is being walked down. §9.2's other two constraints are
`CONFIG.PERF`: `maxUpSteps: 1` and a 10 s cooldown. Verified end to end at HIGH in software
GL: declined once to MED, canvas backing store went 2160/1440 = dpr 1.5, `sessionStorage`
persisted `MED`, and the cooldown held it to that one step across a 40 s scroll.

Not mounted under `?editor`: a camera-authoring session has to see a fixed quality level, or
a keyframe judged at dpr 2 gets reviewed at dpr 1.

## 2026-08-06 · §8.1 · prefetch is keyed on nearest approach, and the queue never idles
Two corrections to the obvious reading of "progress-directed prefetch: always keep tiles for
p+0.15 resident".

**Nearest approach, not containment.** The first implementation ordered tiles by which one
contains the next route point. Only about a quarter of the corridor's tiles have any route
point inside them — the rest are the ground either side, which is what the camera spends the
whole flight looking at. Those had no position in the route order at all, so the directed
queue deferred every one of them to the end: measured, 4 of 41 meshes resident at p 0.00 and
still only 8 at p 0.70, with the flanks streaming in behind the viewer. `tilesInRouteOrder`
now scores each tile by the route fraction at which the hiker comes *closest* to it
(point-to-rect distance, 0 when inside), tie-broken by how far off-route it sits.

**The horizon is a floor, not a ceiling.** §8.1 asks that p+0.15 always be resident; it does
not ask the loader to stop there. 0.15 of a 62 km route is 9.4 km, while the camera sees to
`TILE_FAR` = 20 km — so a strict horizon leaves real gaps on the flanks with only the coarse
ring behind them. Phase B loads everything inside the horizon at `PREFETCH_CONCURRENCY`, and
when nothing is due it trickles the next-nearest tile one at a time, yielding the main thread
between tiles. Bandwidth goes back to the horizon the moment scrolling resumes.

`PREFETCH_CONCURRENCY` is 2, measured rather than guessed: at 4 the parses collide (a 162 ms
long task), and at 1 the queue falls behind the scroll and it gets *worse* (184 / 499 ms),
because more of the loading then overlaps the scroll.

## 2026-08-06 · M6 defect (not a spec deviation) · textures uploaded to the GPU on first render
The biggest single perf find of the milestone, and it was invisible until §9.4's long-task
budget was actually instrumented.

three uploads a texture to the GPU the first time it is **rendered**, not when it is loaded.
So the cost lands whenever the camera sweeps a group of tiles into frustum — and it arrives
as one task, because all of them upload in the same frame. Measured under 4x CPU throttle,
long tasks clustered at p 0.73–0.85 on every single run, which is precisely where this flight
opens out over the Khumbu: 162 ms, then 275 ms, then 594 ms as more tiles were resident.

`Terrain.attach` now calls `gl.initTexture(tex)` the moment a texture resolves, which spreads
the same total work across the loading window where there is nothing to stutter. Worst long
task went **594 ms → ~130 ms**, and the p 0.73–0.85 cluster disappeared.

## 2026-08-06 · M6 defect (not a spec deviation) · a tier step would have reloaded the terrain
`tier` was a dependency of Terrain's load effect, and `App` subscribed to it. So the first
time §9.2's governor stepped quality down, React would have re-run that effect — `root.clear()`
and a full refetch of 26 MB of terrain — at the exact moment the device was already failing
to hold frame rate. Caught by reading the dependency array while wiring the governor, not by
a probe; nothing in the app would have looked wrong until a real phone thermally throttled.

Both ends fixed: `App` reads tier once via `useRef` (it only feeds `antialias`, which is
fixed at context creation anyway), and Terrain latches it in a ref and is no longer keyed on
it. Everything the governor can change — `l0`, `tex`, `dpr` — is read from the mutable
`quality` object at the point of use, never through React.

## 2026-08-06 · M6 · three bugs in the ?stats commit counter itself
The instrument that certifies §8.7's headline AC was wrong in three ways, all of which
surfaced only once M6 started measuring under load. Recording them because every "zero React
renders" claim in M3–M5 rests on this counter.

1. **It latched its baseline on a 1.5 s timer.** Under 4x CPU throttle on a 1.6 Mbps link,
   phase A takes longer than that, so the loader's unmount landed *after* the latch and the
   panel read CHANGED on a page behaving perfectly.
2. **`resetBaseline()` cleared the tally but not the latched string**, so after the first
   §9.2 tier step every comparison ran against a value that no longer existed — permanent
   CHANGED.
3. **The latch was one commit early.** `armBaseline()` ran synchronously inside the
   `setGone` callback, but the loader's own unmount commit lands after it.

Now: the baseline arms from a `useEffect` keyed on the loader being gone — i.e. after the
last commit boot is entitled to — and `resetBaseline` clears both halves. An empty tally
latches as STABLE rather than sitting on "settling", because after a tier step zero commits
is the *best* possible result, not an absent one.

## 2026-08-06 · §4.4 · card enter/exit converted from seconds into progress units
§4.4 specifies the card enter as 0.5 s, the exit as 0.35 s and the stagger as 40 ms. But
§8.6/§8.8 require the cards to be tweens on the scrubbed master timeline, where the clock
is scroll position, not time — a duration in seconds is not expressible there at all
(how long 0.5 s "is" depends on how fast the user scrolls).

Converted preserving §4.4's ratios rather than inventing new ones: `CONFIG.UI.enterP = 0.02`,
`exitP = 0.014` (enter:exit = 1.43:1, exactly 0.5:0.35), and the stagger as 8% of the enter
(40 ms of 500 ms) via `staggerFrac`. Sized so §3's 0.06p windows still hold the card
completely still for ~0.026p — roughly a viewport and a half of scrolling at 1600vh. All
three live in CONFIG per §0 rule 4, and §12 M8's "waypoint micro-timing" ticket is where
they get tuned by feel.

Also in CONFIG.UI for the same reason: `introOutP` and `hudInP`, which express §3's "HUD
fades in at 0.05" and the intro's hold over the first beat.

## 2026-08-06 · §4.1 · added --scene-ink-60 and --scene-ink-15
§8.8 puts the outro on a surface the canvas has faded to `--ink`, so its hairline rules and
secondary text need light-on-dark counterparts to `--ink-15`/`--ink-60`. §4.1 has no such
token. Derived from `--scene-ink` at the same two opacities (§0 rule 2 — nearest specified
token) rather than picking new greys. No existing token changed.

## 2026-08-06 · §4.2 / §5 · font subset carries U+2192, and the intro sub-line is mono
The three faces are cut from the upstream Google Fonts sources with `pyftsubset` over
Google's own `latin` unicode range — with one addition: **U+2192 (→)**, which that range
omits and which §3.1's copy uses twice in the intro sub-line (`Lukla → Base Camp`). Without
it the arrow falls back to a system font mid-sentence. Result: 11.6 / 8.3 / 13.9 KB woff2,
all three self-hosted and preloaded, no CDN (D-16).

Instrument Serif has no → glyph *at all* upstream, so it cannot be subset in. §4.2 does not
assign a face to the intro sub-line; it is set in IBM Plex Mono, which is both the face that
has the glyph and the right call on the merits — the line is a data string
(`Lukla → Base Camp · 62 km · 2,860 m → 5,364 m`), which is §4.2's mono role.

Tooling note: `pyftsubset` needs `brotli` to emit woff2, which is not installed system-wide.
The subsetting ran in a throwaway venv outside the repo — no project dependency added (§0
rule 1), and the three woff2 files are committed outputs like the pipeline's.

## 2026-08-06 · §12 M4 / §8.8 · the editor shot strip is gone; the ElevationProfile carries S1–S12
Closes the M4 entry below, which said M5's profile would replace the temporary strip. Two
bottom-anchored full-width strips would have overlapped outright.

`src/theatre/EditorOverlay.tsx` keeps only what is genuinely authoring-only — the live AGL
readout against §8.5's floor and the current shot hint — and now sits *above* the profile
(`bottom: calc(var(--profile-h) + var(--u))`). The S1–S12 markers moved into
`ElevationProfile`, rendered only under `?editor`.

One consequence of the move worth knowing before the next authoring session: the strip laid
shots out linearly in scroll progress, but the profile's x axis is **distance** (§8.8). Each
shot is therefore drawn at the distance the hiker has reached at that p — so S1 (p 0.00) and
S2 (p 0.06) both land at x = 0, and S12 (p 0.94) lands at the right edge, because §3's
intro/outro dead zones map a range of scroll onto a single point on the route. That is the
honest position on a distance axis, not a bug, but shots inside the dead zones can't be told
apart there; the shot-hint readout still names them.

## 2026-08-06 · §8.6 · the master timeline is pinned to duration 1 with a spacer tween
§8.6 says card tweens are placed on `master` "duration in progress-space; `master` has
duration 1". Nothing was enforcing the second half. A GSAP timeline's duration is whatever
its last child ends at, so once M5 added card tweens the master would have become 0.93 long
(the EBC card's exit), and ScrollTrigger's scrub — which drives *progress*, not time — would
have mapped p 1.0 onto t 0.93, shifting every window by up to 7%.

`master.to({}, { duration: 1 }, 0)` in `createScroll` pins it, so the invariant holds
regardless of what any later milestone adds to the timeline. Measured after: all five cards
enter and exit within 0.0001p of §3's table (see the M5 PR).

## 2026-08-06 · §8.1 · loader byte progress is phase-A only
§8.1 asks the loader to show "real byte progress". Implemented in `lib/loaders.ts` as a
watch list registered before the first request: the phase-A urls and their sizes come from
`manifest.json`'s `files` map (§7.6), and per-file `loaded` comes from the loaders' own
progress events, with any transfer that isn't length-computable jumping to its manifest size
on resolve.

Deliberately *only* phase A (ring + its texture + the first 3 corridor tiles = 6.1 MB at
HIGH). Counting phase B's remaining 20 MB would leave the bar at ~25% at the exact moment
§8.1 releases the intro, which would read as broken. The bar reaches 100% when scroll
unlocks, which is what it is telling the user.

## 2026-08-06 · M5 defect (not a spec deviation) · the digit roll read out both glyphs
Caught by the headless probe. §4.4's altitude roll is a two-glyph column (current above
next) clipped to 1em, and both glyphs are real text — so the HUD's accessible name came out
as `ALT 33,,662233 M` rather than `ALT 3,623 M`. Invisible on screen, wrong in the
accessibility tree and in copy-paste. The incoming glyph now carries `aria-hidden="true"`.
Flagging it here because §10's screen-reader AC is M7's and it would have been found late.

Related, same component: the cards settle at `autoAlpha: 0.9`, not 1. §4.3 makes 90% opacity
part of how a paper panel separates from the terrain, and tweening to 1 writes an inline
`opacity: 1` that silently erases the CSS rule.

## 2026-08-06 · §12 M4 · a generated baseline camera path, so authoring starts from something moving
§12 M4 is [HUMAN] and the 12 shots remain Rajan's. But an empty Theatre sheet holds one pose
forever, so the site rendered a static camera and there was nothing to react to — authoring
12 shots from a blank timeline in an unfamiliar tool, with no reference for what "right"
looks like. `pipeline/gen_camera_baseline.py` computes a working first pass from
`route.json` + the DEM and writes `src/theatre/flythrough.state.json`.

Method: one keyframe per §3 beat (sequence positions 0, 6, 16, 22, 28, 40, 55, 61, 68, 82,
88, 94), camera at a per-shot AGL and fov chosen from §3's descriptions, target leading
400–900 m per §8.5, and a lateral offset on the arc/orbit shots (S4 Namche, S8 Thukla,
S11 EBC, S12 pull-back). Bank/roll stays zero.

**Pitch is set explicitly per shot** (5–16 deg below horizontal), not derived from the
trail's elevation. The first version put the target at `route_elevation + 0.35 * AGL`, which
sits well below the camera and pitched the shots ~40 deg down — 73 deg on S12 — so the flight
read as staring at the ground rather than moving over it (Rajan, on the live build). Small
angles keep the horizon and the massif in frame, which is the whole point of the piece;
S5 and S12 sit at 5 deg because they exist to show Everest. Note the AGL-clearance loop
raises cameras, so targets are re-derived from the *final* height — otherwise any shot the
loop touched silently steepened (S9 came out at 36 deg before that fix).

AGL is validated against the real terrain along the whole *interpolated* path, not just at
keyframes — sampling every 0.5 sequence units against the highest ground within 250 m, then
raising offending keyframes until it clears. Result: **min 175 m** against §8.5's 150 m floor.
Keyframe handles are near-linear (0.5/0.5/0.5/0.5) so the camera doesn't decelerate into
every shot; Rajan can re-ease any of them in studio.

This is a starting point, not a taste pass. Re-running the script overwrites the state file,
so it must not be run after real authoring without saving the exported JSON first.

## 2026-08-06 · M4 defect (not a spec deviation) · Theatre sequence was driven by routeProgress
Caught in review before the authoring pass. `CameraRig` fed `frame.routeProgress` into
`TheatreCameraDriver`, but §3 and §8.5 both define the timeline as
`sequence.position = progress * 100` where `p` is raw *scroll* progress. `routeProgress` is
the eased `CONFIG.ROUTE_EASING` remap and is deliberately different, so every beat landed
in the wrong place — measured against §3's table:

| beat | lands at | error |
|---|---|---|
| 0.06 S2 | 0.000 | 0.060 |
| 0.28 S5 | 0.310 | 0.030 |
| 0.55 S7 | 0.630 | 0.080 |
| 0.68 S9 | 0.770 | 0.090 |
| 0.94 S12 | 1.000 | 0.060 |

All eight beats exceeded §12 M4's ±0.02p AC, the worst by 4.5x. The editor overlay already
used `frame.progress` correctly, so the strip and the camera disagreed — authoring against
it would have put all 12 shots at the wrong scroll positions, and correcting it afterwards
would have shifted every keyframe.

Fix: `setProgress(p)` now always receives scroll progress, matching §8.5.1's interface as
written, and `LinearRouteDriver` applies `pacing()` itself since it is the one that walks
route distance. No spec change.

## 2026-08-06 · §16.1 · M4 executed by GPT-5.6 Terra, not the Claude-specific sonnet alias
§16.1 assigns M4 to Claude Code’s `sonnet` alias. This session was explicitly assigned
GPT-5.6 Terra at high effort; the work remains the same fully specified, harness-only M4 scope.

## 2026-08-06 · §12 M4 / §8.8 · editor-only shot strip, not the M5 ElevationProfile
M4 asks for S1–S12 markers “on the profile”, but the fully interactive ElevationProfile is
explicitly M5 work and does not exist. Added a minimal `?editor`-only bottom strip with the
same progress markers and shot hints instead of pulling M5 forward. This keeps M4 focused on
the authoring harness; M5 replaces the strip with its specified SVG profile and seek behavior.

§3 supplies range boundaries but not individual progress values for the second shot in its
three shared beats. The strip uses the range starts for S1, S2, S3, S5, S6, S7, S9, S10 and
S12, and the midpoint for the paired S4 (0.22), S8 (0.61), and S11 (0.88). All values live in
`CONFIG.CAM.SHOTS`; Rajan may move their keyframes inside the locked beat ranges.

## 2026-08-05 · §5 (pinned versions) · added @types/react, @types/react-dom, @types/three as devDependencies
§5's pinned dependency list doesn't include TypeScript type packages, but TS strict mode
(§0 rule 4 / D-14) requires them for react/react-dom/three. Not a runtime dependency, not
a library substitution — added as the nearest-specified derivation per §0 rule 2.
Versions: @types/react ^18.3.3, @types/react-dom ^18.3.0 (match pinned React 18.3.1),
@types/three ^0.169.0 (exact match to pinned three 0.169.0).

## 2026-08-05 · §7 (pipeline runtime) · pipeline venv uses Python 3.13, not 3.11
§7's header names "Python 3.11 + Node 20"; only Python 3.13 is installed on this Mac
(no pyenv/3.11 available). Nearest-available derivation per §0 rule 2 — not a library
substitution, no pipeline code depends on a 3.11-specific feature. `pipeline/requirements.txt`
pins current-stable versions (rasterio 1.4.3, pyproj 3.7.0, numpy 2.2.1, scipy 1.15.0,
shapely 2.0.6, pystac-client 0.8.5, requests 2.32.3, Pillow 11.0.0) that install cleanly
on 3.13 with prebuilt wheels (no compiler toolchain needed). If pipeline runs ever move to
CI or another machine with 3.11 available, this combination should still work unmodified;
revisit only if a real incompatibility surfaces.

## 2026-08-05 · §7.5 (gltfpack flags) · added `-kv` and `-slb`; `-si` set from the stated triangle targets
Three changes to §7.5's flag string, all forced by what gltfpack actually does:

1. **`-kv` added.** These meshes carry no material on purpose — the app builds
   `MeshBasicMaterial({map})` itself (§8.3/D-10), which keeps ~60 materials out of the
   payload. But gltfpack then sees TEXCOORD_0 as referenced by nothing and strips it,
   producing untextureable terrain. `-kv` ("keep source vertex attributes even if they
   aren't used") is the documented flag for exactly this.
2. **`-si` values changed** to L0 0.28, ring 0.17 (L1 stays 0.5). §7.5 gives both a ratio
   and a triangle target per LOD and the two disagree: measured, `-si 0.35` yields 50.6k
   tris/L0 tile against its stated 35-45k, and `-si 0.5` yields 75.2k on the ring against
   its stated ~25k — 3x over. The triangle targets are what §9.1's <=300k visible-triangle
   budget is built from, and the ring is on screen in every frame, so the targets win.
   Measured after the change: L0 40.5k, L1 8.3k, ring 25.6k — all inside the stated ranges.
3. **`-slb` added**, with a matching change in `03_tiles.py` (§7.3's skirts, below). Tiles
   are simplified independently, so without locked borders neighbouring tiles pull their
   shared edge apart — measured 15.9 m at L0 and 24.6 m at L1, which reads as a terrace
   because the texture stays continuous across it. See the skirt entry for why the flag
   alone wasn't enough.

## 2026-08-05 · §7.3 (edge skirts) · curtain is a separate vertex ring, inset 0.25 m
§7.3 says "edge skirts dropped 60 m"; the drop is unchanged. What's added is *where* the
curtain attaches. Hanging it from the grid's own perimeter vertices makes the tile edge
interior geometry, which gltfpack's simplifier may move — and does, per tile independently,
producing the 15.9/24.6 m seams above. `-slb` only locks *open* boundaries, and a welded
curtain leaves none.

Duplicating the perimeter vertices isn't sufficient either: meshoptimizer merges by exact
position bytes before simplifying, so a coincident ring welds straight back (verified — the
seam figures didn't move). Offsetting the duplicate ring 0.25 m inboard defeats the merge
and leaves the grid a genuine open boundary. Measured at the join afterwards: mean 0.76 m
(L0) / 0.27 m (L1), p99 ~4-5 m, against 15.9/24.6 m before. Residual maxima (9.4 m L0,
23.1 m L1) are isolated cliff edges and stay well under the 60 m curtain, so they show as
no hole. Worst L0-vs-L1 crack is 28.2 m — the 60 m drop covers it 2.1x.

The curtain hanging 0.25 m inboard occludes cracks for any view steeper than
atan(0.25/60) ~= 0.24 deg off horizontal; §8.5 keeps the camera at >=150 m AGL.

## 2026-08-05 · §7.4 (grade recipe) · retuned at M2, and the hillshade multiply moved before the tone curve
§7.4 calls for a "fixed numeric recipe, tune once at M2", which is this. The literal recipe
produced an unusable image on this mosaic; every change below was measured against the three
reference crops (`work/grade_ref_*.png`) the same section asks for.

- **Percentiles taken over the sub-snow population** (`stretch_population_max: 4000`).
  43-49% of this mosaic is snow above 0.40 reflectance, so a P2-P98 stretch over the whole
  histogram puts the white point *inside* the Everest snowfields: median terrain landed at
  0.28 before hillshade and every trekkable valley read near-black. P2/P98 are unchanged as
  spec'd — only the population they're computed over.
- **Hillshade normalised to mean 1.0 before multiplying.** A raw 315/45 hillshade averages
  0.588 here, so multiplying by it dropped global exposure ~41% on top of the real terrain
  shadow already present in a 42-degree-sun November scene. Normalising makes the multiply
  a pure relief *modulation*, which is what "opacity" is meant to control.
- **Hillshade multiply moved ahead of the soft knee.** §7.4 lists it last; applied there it
  re-blew every highlight the knee had just rescued (the normalised hillshade peaks near
  1.7 on sunlit slopes), clipping 60% of the EBC frame. Multiplying first and tone-mapping
  the lit result is the ordinary render order — albedo x light, then compress to display.
  Same knobs, ~23% clipped.
- **Soft knee normalised against a `snow_ceiling` (3.0) instead of 1.0.** The spec's form
  forces x=1.0 -> y=1.0, flattening everything brighter into one white — and here
  "everything brighter" is the Khumbu Glacier's flow lines, icefall and moraine at up to
  3.9x the terrain white point, i.e. the payoff shot of the whole piece.
- **Constants retuned:** `snow_knee` 0.85 -> 0.60, `shadow_lift` 0.06 -> 0.18,
  `hillshade_opacity` 0.65 -> 0.55. `saturation`, `blue_bias`, `blue_bias_below` unchanged.

All of it lives in the `GRADE` dict at the top of `04_imagery.py`, and `work/mosaic_raw.tif`
is cached, so M8's "grade tweaks" ticket is a constant edit plus a ~20 s re-grade.

## 2026-08-05 · §7.2 (route smoothing) · smoothed elevation clamped to ±2.5 m of the DEM
Found at M2 when §7.7's route-vs-terrain gate went live: it failed at **14.99 m** against
its own <8 m limit. Decomposed over 625 samples spaced 100 m along the route:

| source | max | p95 |
|---|---|---|
| Savitzky-Golay smoothing vs raw DEM | 12.63 m | 5.51 m |
| L0 mesh (simplified) vs raw DEM | 4.94 m | 2.60 m |
| **combined (the gate)** | **14.99 m** | 5.68 m |

So the smoothing dominated, not the mesh — §7.2's window 11 is a 275 m window at 25 m
point spacing, and on the switchbacked Namche climb (worst sample, km 19.1) it cuts
straight across the zigzags. Confirming the mesh side is near-irreducible: re-encoding L0
at §7.5's literal `-si 0.35` instead of 0.28 left the max *unchanged* at 8.16 m, because
that residual is the difference between bilinear DEM sampling and linear interpolation
across triangles, not simplification loss.

Fix: keep §7.2's filter exactly as specified and clamp its output to within
`MAX_SMOOTH_DEVIATION_M = 2.5` of the raw DEM sample. This bounds the dominant error term
by construction instead of weakening the denoising everywhere to fix a few steep sections
(shrinking the window to 5 was tried first and still failed, at 8.16 m). 22.5% of points
clamp; max drift was 13.2 m. Result: **max 6.48 m, p95 3.42 m — gate passes.**

Side effect: `route.json` totals changed, still well inside §12 M1's AC — dist 62.41 km
(unchanged, it's horizontal), ascent 5279 m -> 5528 m (AC 5-7 km). Waypoint progress values
and the Kala Patthar vantage were reprinted; STATUS.md carries the current ones.

## 2026-08-05 · §6 (repo structure) · added `pipeline/build_manifest.py`, `viewer.html`, `src/viewer/`
Three files not in §6's tree:
- `pipeline/build_manifest.py` — §7.5 requires 05_encode.sh to emit manifest.json with byte
  sizes and sha1s; that needs real JSON handling, so it's a Python helper the shell script
  calls rather than a heredoc.
- `viewer.html` + `src/viewer/main.tsx` — the scratch viewer §12 M2's AC requires ("a viewer
  scratch page renders all tiles + ring correctly positioned with textures"). Vite only
  builds `index.html`, so this serves at `/viewer.html` in dev and never enters a prod
  build (verified: absent from `dist/`, and the viewer source is absent from the JS bundle).
  Throwaway by design — no fog, LOD or tier logic, all of which is M3's `Terrain.tsx`.
- `seamcheck.html` — a narrower dev probe that loads 2x2 adjacent tiles at a fixed camera
  and AGL (`?tiles=0_0,1_0,0_1,1_1&agl=200&lods=l0,l1,l0,l1&wire=1`), for inspecting one
  tile join at a time. Same dev-only story as `viewer.html`.

Also added to `public/decoders/` (which §6 does list, as "meshopt + basis, vendored"):
`meshopt_decoder.module.js` and `basis/` copied out of the pinned `three@0.169.0` — no new
dependency.

## 2026-08-06 · §12 M3 (placeholder camera height) · 400 m -> 200 m, Rajan's call
§12 M3 specifies "a placeholder linear camera path along the route at 400 m AGL".
Set to 200 m after Rajan compared 15 / 150 / 400 / 1500 m directly via the `?agl` override.
Still clears §8.5's 150 m floor. Lives in `CONFIG.CAM.placeholderAGL` per §0 rule 4.

M4's authored camera replaces `LinearRouteDriver` outright, so this affects only how M3
reads on its own — but it is the reference the 12 shots will be keyframed against, so it is
worth having settled.

**Closed with it:** the pursuit of finer ground texture. The shipped imagery is 3.91 m/texel
and verified good (see the §9.3 entry); the remaining softness is anisotropic filtering,
now raised to 16, plus `TILE_FAR` handing the mid-distance massif to the ring's coarser
14.5 m/texel. Pushing `TILE_FAR` to ~30 km would put real tiles on those peaks at roughly
+40k triangles (~295k against the 300k gate) — offered and declined for now. Revisit at M8
if the horizon reads flat once the authored camera is in.

## 2026-08-06 · §9.3 (anisotropy) · 4 -> 16 on HIGH
§9.3 specifies anisotropy 4 on HIGH. This camera looks *along* the ground rather than down
at it, and at grazing angles the texture footprint per screen pixel is extremely elongated;
mip selection follows the long axis and picks a blurry level almost regardless of camera
distance. That is why the ground read as equally soft at 15 m, 150 m and 400 m AGL — the
altitude was barely the variable. 16 is the practical ceiling (clamped to the GPU's
reported max) and costs nothing measurable on desktop.

Ground truth for the record: the shipped `-1_0_2048.ktx2` decodes to 2048x2048 over an 8 km
tile = 3.91 m/texel, with forest, moraine, river and glacier all clearly present. The
imagery is not the limiting factor at mid distance.

## 2026-08-06 · §3 / §8.5 (camera altitude) · OPEN QUESTION FOR RAJAN, not yet actioned
M3's placeholder flies §12's specified 400 m AGL and the ground reads as flat patches of
colour with no detail. Measured, this is a data limit rather than a rendering fault.

Sentinel-2 (D-06) is 10 m/px. With a 55-degree vertical fov on a ~1000 px viewport, ground
metres per screen pixel is 2*AGL*tan(27.5)/1000, so one source pixel spans:

| camera AGL | screen px per 10 m source pixel |
|---|---|
| 180 m (§3's S9 moraine shot) | 53 |
| 250 m (§3's S2 river-valley shot) | 38 |
| 400 m (§12's M3 placeholder) | 24 |
| 800 m | 12 |
| 1,500 m | 6.4 |
| 3,000 m | 3.2 |
| ~9,600 m | 1.0 (pixel-sharp) |

Rendered side by side from the graded mosaic, 400 m shows 42 source pixels across the frame;
Namche's painted roofs and the trail switchbacks first resolve around 1,500 m; the full
valley with river, forest and terraces reads at 4,000 m.

**Correction (same day):** the table above is for ground *directly beneath* the camera,
which is a small part of a forward-looking frame. Terrain 2-5 km ahead resolves at roughly
0.5-1.3 screen pixels per texel even from 400 m — i.e. sharp. So low altitude only softens
the ground immediately below, and is NOT the main reason the scene reads flat. The larger
causes are anisotropic filtering at grazing angles (see the §9.3 entry) and `TILE_FAR`
handing the mid-distance massif to the ring's much coarser 14.5 m/texel. §8.5's 150 m floor was set for DEM blockiness; the
imagery binds much earlier.

Not actioned unilaterally because §3's beat table is locked spec and this is a look
decision. Options: (a) raise the shot list's altitudes so the imagery carries, roughly
1,200 m+ for anything meant to read as ground detail; (b) keep the low beats and accept
soft, impressionistic ground there, leaning on speed and haze; (c) revisit D-06 for a
higher-resolution commercially-usable source, which the brief's licensing constraints make
unlikely. `?agl=<metres>` overrides the placeholder so the difference can be seen directly.

## 2026-08-06 · M3 defect (not a spec deviation) · terrain was left in raw quantized space
Recorded because it invalidates earlier M3 measurements. `loaders.loadMesh` baked the glTF
node transform into the geometry to avoid per-frame matrix math. gltfpack quantizes
positions (KHR_mesh_quantization) and puts the dequantizing scale/offset on the node — the
ring is `scale 4.401, translation [-27307.7, 818.2, -34291.9]` over raw 16-bit values — and
the baking did not survive, leaving geometry in raw quantized space. Diagnosed from the
scene's world bbox: `x -6514..65507 z -17609..65375`, where 65507 is ~2^16, against an
expected `x -27308..31956 z -34292..37811`.

One bug, three symptoms, all of which looked like separate problems: tiles sat tens of km
from the route so the flight appeared to pass far from the mountains; the AGL raycast found
nothing beneath the camera (0 hits in 313 rays); and the terrain rendered as a floating slab
with a visible underside because only scattered tiles were near enough to draw.

Fix: keep three's node hierarchy, as the M2 scratch viewer does — its placement verified
exact at 0.00 m. A few hundred matrix multiplies a frame for ~60 tiles is not worth the
risk. After: bbox `x -27308..31957 y 818..8735 z -34292..37811`, AGL reads 351 m.

**Any M3 perf number measured before this — including the 375k triangle peak that motivated
`MAX_L0_TILES` — was taken against mis-placed terrain and needs re-reading.** The cap is
still correct as a bound; its sizing should be re-checked.

## 2026-08-06 · §8.9 / §8.3 · `MAX_L0_TILES` cap, and FOG.falloff retuned from measurement
Two more corrections after M3's second in-browser measurement.

**`CONFIG.MAX_L0_TILES = 4`.** The TILE_FAR cutoff alone left visible triangles at 375,024,
still over §9.1's 300k. Distance-based LOD can't bound the budget: 7 L0 tiles fell inside
LOD_NEAR at once, and 7 x 40.5k = 284k before the ring, the L1s or the route line. Two
offline simulations under-predicted this (269k with AABB culling, 278k after switching to
the bounding spheres three actually uses) because neither models the camera's smoothing lag
swinging the view. Capping L0 to the N nearest makes the worst case arithmetic instead of a
tuning guess. Expected ~254k. LOD_NEAR stays at §8.3's 10 km and still decides *when* detail
is worth having; the cap only bounds *how much*.

**`FOG.falloff` 6.5e-4 -> 1.5e-4.** §8.3's height term scales fog by
exp(-(worldY-camY)*falloff), so terrain below the camera is amplified. At 6.5e-4 a valley
floor 2.5 km down gets exp(2500*6.5e-4) = 5.1x — and this camera flies 400 m above 3-4 km
deep Khumbu valleys, so nearly everything it looks at was multiplied into solid haze. The
frame measured as a flat grey wash with no readable terrain, failing §12 M3's "fog reads as
aerial haze" AC outright. At 1.5e-4 the same drop is 1.45x, restoring the intended gradient:
~26% haze at 5 km, ~46% at 10 km, ~70% at 20 km where TILE_FAR hands off to the ring.
`density` and `hazeColor` are unchanged.

**AGL raycast, third attempt.** Filtering `scene.children` by type missed on 99/99 rays; an
exported terrain handle missed on 313/313. Both tried to single out the terrain. Everything
that isn't terrain now opts out of raycasting via `NO_RAYCAST` and the probe simply casts at
the scene, which removes the lookup rather than trying to get it right.

## 2026-08-06 · §8.9 (config) · added `CONFIG.TILE_FAR`, and why LOD_NEAR was not the lever
M3's first real-browser measurement broke §9.1's visible-triangle budget: **424,848 against
a 300k ceiling** at 60 fps. §8.3's LOD rule only chooses between L0 and L1 by distance, and
tuning `LOD_NEAR` turned out not to fix it — simulating the whole flight against the shipped
meshes (LinearRouteDriver path, real frustum culling, exact per-tile triangle counts) showed
the peak barely moving: 378k at 10 km, still 330k at 4 km. The peak sits at p≈5% in the open
Lukla valley and it is **L1** tiles that dominate — ~27 of them in frustum at once, 8,276
tris each ≈ 223k, with L0 a minor term.

The ring mesh already covers that same ground, so those distant corridor tiles were paying
triangles for nothing. `CONFIG.TILE_FAR = 20_000` hides a corridor tile past 20 km (same
hysteresis as the LOD swap) and lets the ring stand in. Safe there because §8.3's fog has
hazed 20 km terrain ~59%, and the ring's texture is 14 m/px against ~19 m of ground per
screen pixel at that range — finer than the display can resolve.

Simulated peak after the change: **269,534 tris / 12 draw calls**, holding at the
hysteresis upper bound of 21 km. §8.9 presents CONFIG as an "excerpt", so this is an
addition to it rather than a change to a specified value; `LOD_NEAR` stays at §8.3's 10 km.

## 2026-08-06 · §8.5 (camera) · LinearRouteDriver takes its heading from two fixed anchors
Found by the same simulation, as a NaN in the frustum maths at p=1. The placeholder driver
aimed at `sample(d + LEAD)` clamped to the route end, so once d passed `total - LEAD` the
target collapsed onto the camera's own position, `lookAt` degenerated and the camera snapped
to staring straight down for the entire outro (§3's p 0.94–1.00). It now derives the heading
from `sample(d)` → `sample(d + LEAD)` anchored so the two are always LEAD apart, which stays
valid through p=1. M4's Theatre driver replaces this class outright, but the same trap is
worth knowing about when authoring the S12 pull-back.

## 2026-08-06 · §6 / §12 M3 · added `lib/instrument.ts`, `scene/FrameProbe.tsx`, and Sky at M3
Three additions at M3, none of which change specified behaviour:

- **`src/lib/instrument.ts` + `src/scene/FrameProbe.tsx`** (not in §6's tree) — dev-only,
  mounted behind `?stats`. §12 M3's "zero React renders during scroll" AC is otherwise only
  checkable with a React DevTools profiler screenshot, which needs a human at a GPU browser;
  a React-commit counter makes the same claim falsifiable from the page. FrameProbe reports
  draw calls and visible triangles, which are §9.1 budgets and so are milestone numbers in
  their own right, plus camera position and AGL that §9.4/M4 need anyway.
- **`?autoscroll=<seconds>`** — drives the full track top to bottom. Makes the render-commit
  AC machine-checkable and gives §9.4's "full scroll-through capture" a repeatable form
  rather than a hand-scrolled one.
- **`Sky.tsx` built at M3.** §8.2's scene graph lists `<Sky/>`, but §12's M3 sentence names
  only scroll/store/Terrain/RouteLine/CameraRig. Built here because M3's "fog reads as
  aerial haze" AC isn't judgeable against a flat clear colour — the haze has to meet a sky
  of the same colour at the horizon for distant terrain to dissolve rather than end on a
  hard silhouette. Zenith/horizon colours are §8.2's as written.

## 2026-08-05 · §7.6 (manifest schema) · added a flat `files` map alongside the spec'd shape
§7.6's schema carries texture entries as plain filenames (`"tex": {"hi": "3_7_2048.ktx2"}`),
but §7.5 also requires byte sizes and sha1s, which don't fit that shape without duplicating
every url. The §7.6 shape is preserved exactly for everything the app reads; sizes/hashes
live in one flat `files: {name: {bytes, sha1}}` map, which is also what makes
`06_validate.py`'s "every manifest entry exists on disk" check a single loop. Also added:
`payload: {high, low}` (computed tier totals) and `imageryDate`.

## 2026-08-07 · §8.5 (camera) · a second camera driver, procedural, for UTMB only
§8.5 specifies one camera: twelve authored Theatre shots, with "bank/roll = 0 always". That
is still exactly what EBC flies, unchanged and still signed off. UTMB now flies a second
implementation behind §8.5.1's `CameraDriver` seam — `TrailCameraDriver`, selected by
`CONFIG.CAM.mode`, overridable per-load with `?cam=theatre|trail`.

**Why this isn't a tuning change.** Authored keyframes are absolute positions in a course's
local metre frame, so they cannot transfer between courses; a second course needs a second
set regardless. The question was only whether to *author* twelve more or *derive* them. For a
loop, deriving is the better answer and not merely the cheaper one: a trek is a journey with
a destination, and §8.5's held, arcing, pulled-back shots exist to keep showing you that
destination. A race has none. What a course actually is, is the shape of the ground arriving
one turn at a time — so the camera is bolted to the route line, uses a short lead so the aim
swings through each switchback instead of averaging it away, and **banks**, which is the one
place §8.5's text is contradicted rather than extended. On a course the lean is information:
it is how a turn reads as a turn rather than as the world sliding sideways. Roll is opt-in
per pose (`CameraPose.roll`, optional), so both §8.5 drivers leave it at zero and the EBC
render path is untouched — verified by capture at p 0.36, pixel-unchanged.

This also converts §8.5.1 from a seam that was never exercised into one that carries two live
implementations, which is what makes the flythrough reusable across course *types* rather
than across courses of the same type.

**Three failures on the way, all worth keeping** because each looked like a different problem:

1. **165 m AGL — frame was solid hillside.** Read as "too low". Only half true.
2. **600 m AGL — still solid hillside.** Which is what proved altitude was not the cause. The
   real fault was that the camera's height was measured from the *peak* trail elevation in the
   smoothing window while the target's was measured from the *mean* elevation ahead. Those are
   different bases, and wherever the window spanned a col — most of a seven-col course — they
   differed by hundreds of metres over a 420 m lead, i.e. a ~45° downward stare into the
   ground. Pitch is now stated as an angle (`pitchDeg`), which cannot drift with terrain.
3. **Correct pitch, but no route line in frame.** The camera sat directly over the trail, so
   the line left the frame beneath its own feet. Fixed with `TRAIL.back`, a chase offset. This
   is not cosmetic: D-22 reveals the line only *behind* the hiker, so a forward-looking camera
   parked on top of the route can never show any of it.

Related, same session: `RouteLine`'s `LIFT_M` moved from a bare constant to
`CONFIG.ROUTE_LINE_LIFT_M` (§0 rule 4) and raised to 35 m for UTMB. 12 m is right when the
line is read from 400–1,400 m up; at 600 m over steeper ground the L1 mesh's simplification
error exceeds it and the line renders *inside* the terrain — captured at p 0.57 with the
hiker marker visible and the line beneath it not. EBC keeps 12 m.

## 2026-08-07 · §8.8 (HUD) · third field is per-route: `DAY n` for a trek, `D+ n M` for a race
§8.8 fixes the HUD as `ALT 3,440 M · KM 19.2 · DAY 03`. `DAY` is meaningless on UTMB: it is a
single 46h45 push, and route.json's `days` is an itinerary figure `02_route.py` computes for
a trek — it was rendering `DAY 03` on a race that has no days at all. The field is now chosen
by the route module (`HUD_THIRD`), and UTMB shows cumulative ascent, which is the number the
race itself leads with (9,900 m+) and, unlike elapsed time, is a property of the course rather
than of a runner. `lib/route.ts` gains `ascentAt(d)`, integrated over `profile.json`'s ~300
smoothed samples rather than route.json's ~6k raw ones — summing positive deltas over a 25 m
densified line accumulates DEM noise into a total well above the published figure.

## 2026-08-07 · §8.8 (HUD) · UTMB counts the *race's* distance, not our line's
Added `lib/race.ts` and a `CHECKPOINTS` table per route (empty on EBC, so this is inert
there by construction rather than behind a flag).

Our UTMB line is 157.5 km; the course is 177 km. The gap is not error in the elevations —
ascent is 9,923 m against the official 10,038 m, and the published checkpoint altitudes agree
with our DEM to within ~20 m nearly everywhere — it is that a shortest-path trace between
named anchors takes the direct thread wherever the race takes a marked variant.

The honest-*looking* option is the wrong one here. Counting our own metres would print
`KM 157.5` at a finish line the world knows as 177 km, and would put all fourteen published
cut-offs at numbers that match nothing. So the HUD counts the race's distance, through a
piecewise-linear map built from the twenty checkpoints that correspond to one of our route
anchors by name. Each pair is an exact, independently-sourced tie point; the map is monotonic
by construction, so the counter can never run backwards, and per-segment stretch is bounded
and always anchored at a real named place. It is a **display transform only** — camera,
terrain, route line, pacing and the hiker marker all still work in our metres.

Also new: a second HUD line, `NEXT ARNOUVAZ · 101.9 KM · CUT SAT 06:15 PM`. This is the one
thing on screen that only a race can have, and it is the strongest argument the piece makes
that it is showing a *course* rather than a landscape.

**Two route defects the official table exposed**, both in the anchors and both fixed by
tracing the real course line rather than inferring it (see ROUTES.md):
- **Arnouvaz reads 2,078 m against a published 1,772 m.** Not a DEM error — our anchor is
  snapped ~300 m up the climb rather than at the refuge.
- **The Val Ferret section takes the wrong variant.** The course runs Refuge Bertone →
  Refuge Bonatti → Arnouvaz along the balcony; our line goes over Col Sapin (2,440 m) and Col
  Entre Deux Sauts (2,530 m), which is a higher TMB variant. This is also what drags Arnouvaz
  up, and it inflates the ascent figure that otherwise looks reassuringly close.

## 2026-08-07 · §8.3 / §8.2 · generated terrain micro-detail, checkpoint posts, and a colophon
Three additions, all from Rajan's review of the UTMB build.

**`CONFIG.DETAIL` — generated micro-detail in the fog shader.** Tiles are 8 km at 2048 px,
i.e. ~3.9 m/texel, and the trail camera now reads the ground from 420 m, so the imagery is
magnified several times past the point where it holds any detail; whole hillsides resolve to
flat colour. Real resolution is not available: 4096 px tiles would take the HIGH payload from
31.4 MB to **~98 MB** against §9.1's hard 32 MB gate, which is not a tuning question. So the
high-frequency component is generated — two octaves of value noise modulating brightness,
faded out with distance, applied before the fog so range dissolves it exactly like real
ground texture would. It carries no information and does not pretend to; it is grain at a
spatial frequency the imagery no longer has. Amplitude is capped low deliberately: anything
that competes with D-27's baked hillshade destroys the one signal that genuinely describes
the landform. `?detail=<amp>` overrides it, and 0.25 vs 0 captures are what set the value.

**`CheckpointMarkers.tsx` — 60 m posts at each of the 31 checkpoints.** The other half of the
same problem: at ~3.9 m/texel there is nothing at human scale anywhere in frame, so the eye
has no way to read distance or size. A post gives the terrain something to be big next to,
and thirty-one of them make the course legible as a course. Sized for legibility rather than
realism — a real aid-station flag is ~3 m and would be sub-pixel from any height this camera
flies. One draw call each for posts and caps from a hand-merged geometry, and **no per-frame
work at all**: checkpoints do not move, so unlike the hiker there is no update path to keep
off the React commit path. Post is ink, cap is signal — thirty-one orange posts would turn
signal orange from "the route" into "a thing", which is what §4's reservation prevents.

**`data/author.ts` + the colophon.** §3's epilogue was written as the end of a *trek*: stats,
pitch, CTA. That is the right ending for the story and the wrong one for a portfolio piece,
because a reader arriving from LinkedIn has just watched something they cannot place — video,
template, or built thing. The colophon answers that once, at the end, after the piece has
earned the question. Shared across routes, because it describes the author and the engine.

One correctness note on it: the copy runs on **every** route, so it may only claim what is
true of all of them. A first draft said "the course is the official GPX", which is true of
UTMB and false of EBC, whose line is traced from OpenStreetMap.

Also route-scoped alongside it: §3's third epilogue stat was "DAYS ON TRAIL", which a single
46h45 push does not have. UTMB shows the time limit instead — the constraint the whole course
is designed around. Same fix as §8.8's third HUD field.

## 2026-08-07 · non-goal "no multi-trek library" · a showcase hub at `/`
The brief's non-goal rules out a route selector, and `vite.config.ts` says so in as many
words. This does not add one: `__ROUTE_ID__` is still a build-time constant, each course is
still exactly one deployment's worth of app, and there is still no per-request branching
anywhere in `loaders.ts`. What is added is a **static page that links to whole builds** —
outside every course bundle, shipping no JavaScript at all.

The distinction is the one the non-goal was protecting. A selector inside the experience means
runtime route state threaded through config, copy, assets and the camera; a door in front of
two finished experiences means none of that. The non-goal keeps its teeth.

`scripts/build-all.mjs` assembles `dist-all/`: the hub at the root, `ebc/` and `utmb/` as full
builds under their own `base`, and `public/` copied **once**. That last part is the only
subtle bit — Vite copies `public/` into every build, and `public/assets/` is ~70 MB across
both courses, so the naive version duplicates all the terrain per course. Each course build
runs with `SKIP_PUBLIC=1` and asset URLs stay absolute, so they resolve from any subdirectory.

**This moves EBC's URL from `/` to `/ebc/`.** Live links, including the LinkedIn post, point
at the root, which now serves the hub rather than the trek — better for a portfolio, but it
is a real change and the root's OG tags still describe EBC rather than the showcase. Nothing
is deployed: §15.4 makes that Rajan's call, and this is exactly the kind of change that
should be looked at before it goes out.

## 2026-08-07 · §8.8 · a three-control cluster (PLAY / RELIEF / FIGURES)
Rajan asked for buttons exposing what the piece can already do, which until now lived only in
query flags and keyboard shortcuts nobody arriving from a link would find.

The restraint is the design. §13 risk 7 says the piece must not read as a tech demo, and a
control panel is exactly how that happens — so this is three controls, not eight, in the
corner the lone RELIEF toggle already occupied, at the same size and weight, in §4's mono at
HUD scale. Everything else stays where it is: the elevation profile is already a scrubber,
1–5 already jump chapters, and `?stats` stays a developer flag rather than becoming a
user-facing readout. `ReliefToggle.tsx` is absorbed and deleted rather than left alongside.

**PLAY is the one that earns its place.** This is a scroll piece, so on any screen nobody is
touching — a second monitor, a phone handed across a table, a shared call — there is
otherwise no way to see it move at all.

Two things found by building it, both worth keeping:

**1. The camera could fly through terrain, and this is a real defect, not a control one.**
§8.5's 150 m AGL floor is a property of the *authored* path, checked once when keyframes are
generated. A procedural driver damped toward a moving target has no such guarantee: on a fast
climb the damped position lags the driver's and the camera ends up under the ridge it is
flying at. It appeared as sliced terrain the first time PLAY scrolled the piece quickly, and
it exists because the camera was lowered 600 → 420 m, which removed the clearance that had
been absorbing the lag. `CameraPose.floorY` now carries the floor and `CameraRig` enforces it
on the *smoothed* position, so §8.5's floor holds on the frame actually rendered. Optional on
the pose, so §8.5's authored camera is untouched.

**2. A correction to my own diagnosis, recorded because the wrong version was briefly in a
code comment.** `play()` was first written as rAF + `window.scrollTo`. Headless capture showed
the chrome never fading in, which I attributed to fighting Lenis for ownership of the scroll
position, and rewrote it through `lenis.scrollTo`. The rewrite is the right call on its own
merits — Lenis owns scroll state and cancels on user input for free — but it was **not** the
cause: the pre-existing `?autoscroll`, which is rAF + `window.scrollTo` and has been used for
real screen recordings, behaves identically under the same harness. The master timeline does
not advance during any programmatic scroll *in headless capture*. An artefact of the harness,
not of either implementation. Worth verifying PLAY once in a real browser regardless.

## 2026-08-07 · §8.5.1 · the trail camera, re-derived from measured yaw rate
Rajan flew the UTMB build and reported it jittery to the point of nausea. That is a motion
defect, invisible in stills, so it was fixed by measuring rather than by eye: the driver and
the rig's damping were replicated offline against `route.json` and scored over a full 95 s
playback at 60 fps.

The first version was **median yaw 48.6 deg/s, p95 248, peak 1,238** — the view turning three
times a second — with the horizon rolling at a median 39 deg/s. Comfortable panning is single
digits. The report was exactly right and the numbers say why.

**The design error was aiming at the wrong experience.** The short heading baseline (±210 m)
was chosen so the camera would swing through each switchback, on the theory that this puts a
viewer *on* the course. It does the opposite: a camera that yaws through every turn hides the
zigzag it is following, and a viewer wants to *see* the turns, not take them. As implemented
now — path smoothed over ±2 km, aim a point on that smoothed path 1.2 km ahead, camera 1.2 km
behind it, bank cut from 14 deg to 2 — the numbers are **median 8.3 deg/s, p95 34, peak 168**:
5.9x, 7.3x and 7.4x better, with the hiker held a median 6 deg off centre so the subject never
leaves frame.

Two wrong turns on the way, both of which *looked* like progress:

1. **Heading from a very long chord (±6 km).** Beautifully stable — median 4.3 deg/s, peak 41,
   the best yaw numbers of anything tried — and useless, because a chord points along the
   valley rather than at the trail, so the route line and the hiker marker left the frame
   entirely. Stability is not the objective; it is a constraint on showing the subject.
2. **A narrow height window against a wide path window.** Path smoothing lifts the camera
   because height is taken as the peak trail elevation across the same window, so narrowing
   the height window to ±700 m looked like a clean win: median flight height fell from 700 m
   to 438. It also flew the camera **into a mountain**. Smoothing displaces the camera up to
   ~2 km sideways off the route, and height was still being measured from the *trail's*
   elevation rather than the ground beneath it.

The second one is the one worth remembering, because the metric hid it: clearance was being
scored against the trail, which cannot see terrain the camera has drifted over. Re-scored
against the DEM under the camera, that configuration had a **minimum clearance of 5 m and 3%
of the flight inside the ground**. `heightM` is now matched to `pathM` and the DEM check is
part of the simulation: minimum 164 m, nothing under §8.5's 150 m floor, median 487 m.

Also fixed here, and a defect of my own making: a bad CSS splice while adding the control
cluster left a stray `}` immediately before `.wp-card`, and a CSS parser discards the rule
following an orphan brace. Waypoint cards lost their paper panel, their width and their
vertical centring, and rendered as bare text over the terrain colliding with the HUD — on
**both** routes. Caught because Rajan asked whether the cards looked right; they did not.

## 2026-08-11 · §7.3/§7.4 · `03_tiles.py` and `04_imagery.py --cut` now clean their own work/ dirs
Known gap logged in STATUS.md's UTMB section: neither stage cleared its output directory before
writing, so a config change that alters which tiles exist or which get L0 (route buffer, tile
grid, origin) could leave a stale `work/<route>/tiles_raw/l0/{id}.glb` or `tex/{id}_{res}.png`
from a previous run sitting next to the new `tilemap.json`. `05_encode.sh` globs those
directories by filesystem contents, not by the current tilemap, so a stale file gets packed and
committed as if it belonged to the current run — geometry or texture keyed to an old origin/grid
under a tile id the new tilemap also uses. This is what produced a plausible-but-wrong terrain
tile once (`pipeline/run_utmb.sh` grew a manual `rm -rf work/utmb/{tiles_raw,tex,tiles_check}` as
the workaround). Fixed at the source: both stages `shutil.rmtree()` their own output dir before
writing (mirroring `05_encode.sh`'s existing `rm -f "$ASSETS"/*.glb "$CHECK"/*.glb`, which is why
`tiles_check` needed no separate fix — it's already fully rebuilt from a now-clean `tiles_raw`
every run). `run_utmb.sh`'s manual cleanup line is removed as redundant.

Verified on all three routes (inject a fake stale file into `tiles_raw/l0` and `tex`, re-run the
stage, confirm it's gone) and with a full re-run through `06_validate.py`: EBC, UTMB and NYC all
pass, and `public/assets/` came back byte-identical to what was already committed — this was a
pure hygiene fix, no output changed. `git status --porcelain public/assets` empty on all three
after the full 03→06 re-run.
## 2026-08-11 · §7.2 (route-lift) · bridge decks rescaled against OSM height, not just the GPX
STATUS.md flagged this as open: the Queensboro crossing's own lift (from the official GPX's
elevation, `02_route.py`'s existing `BRIDGE_LIFT_MIN_M` mechanism) peaked at 13 m against a real
deck around 40 m. The GPX has the right *shape* — it correctly identifies where the course rides
a structure rather than the ground — it just undershoots the *scale*, presumably GPS noise under
steel over water rather than a real 13 m deck.

Checked what OSM actually has for all five bridges the course crosses before assuming a fix was
possible: only Queensboro's `man_made=bridge` way carries a `height` tag (`height=40`, which is
exactly the number STATUS.md's "real ~40" cites — not a coincidence, presumably where that figure
came from). The other four don't carry one at all. So the fix is a correction where OSM actually
has data, not a general replacement: each `structureSpans` entry's centroid is tested against
`man_made=bridge` way footprints (fetched from Overpass, cached to
`work/nyc/osm_bridge_heights.json`) — first by nearest-centroid distance, which put Queensboro
372 m from the *whole bridge's* vertex-average centroid (it's a ~2 km footprint; the span is one
crossing point on it) and nearly missed a real match on an arbitrary threshold. Switched to
polygon containment instead — the way is mapped as a closed area covering the full structure, so
the span centroid sits *inside* it at distance 0 — which is a property of the geometry rather
than a tuned number. Where a match has a `height` tag, the GPX-derived lift profile for that span
is rescaled (not replaced) so its peak matches the tag, keeping the GPX's shape and correcting
only its magnitude. Queensboro now peaks at ~40.5 m. The other four spans are untouched — still
the GPX-only lift, exactly as before (verified: total ascent moved only on the Queensboro span,
`06_validate.py`'s structure-exclusion count is unchanged in kind, just fed a corrected height).
EBC and UTMB re-verified byte-identical route.json/profile.json (UTMB has a track and bridges of
its own, but none of its lifted spans matched an OSM `height`-tagged way, so the new code path is
a no-op there — confirmed by diff, not just by absence of a printed match).

## 2026-08-11 · §7.3 (buildings) · NYC Open Data height join, and a New Jersey leak it uncovered
STATUS.md's other open item: 19% of buildings had no `height`/`building:levels` tag and fell
through to the per-tile local median (CITY.md, e19afe7). NYC Open Data's own Building Footprints
(`data.cityofnewyork.us/resource/5zhs-2jue`, DOITT — the dataset OSM's NYC buildings were bulk-
imported from in the first place) has `height_roof` (feet) for essentially every real NYC
building, so `07_buildings.py` now spatial-joins it in as a tier between the OSM tag and the
local-median fallback: fetched chunk-by-chunk over the same bboxes already used for the Overpass
extract (cached to `work/nyc/nyc_open_data/`, ~265k footprints, one host so no mirror rotation but
the same capped-backoff retry), indexed by centroid (`shapely.strtree.STRtree`, already a pattern
in this file for the skyline pass), matched to each untagged OSM building's centroid within 15 m.
Portal reachability checked both before writing this (interactively) and at the top of every run
(a probe request) — a mid-run outage degrades to the old local-median behaviour rather than
failing.

**First run: the join barely moved the number** — 2,081 matched, default rate only dropped
19% → 18%. Distance to nearest DOITT record for the unmatched set was almost always either <2 m
(a real, close match — the 15 m radius wasn't the limiter) or >500 m (no record anywhere nearby),
so this wasn't a matching-tolerance problem. Plotting the >500 m set showed 46,231 of 50,123 of
them clustered at lon < -73.98, lat > 40.74 — and that is the tell: `nyc.json`'s
`buildingExtraBboxes` "Manhattan" rectangle, `[-74.02, 40.7, -73.907, 40.882]`, is a single box
wide enough for Battery Park's real -74.019 west edge, but Manhattan tapers going north — at
Inwood, the same latitude the box's west edge still sits at -74.02, the island itself is really
at about -73.93. Everything between is New Jersey's Hudson Palisades waterfront (Weehawken to
Fort Lee), which OSM maps like anywhere else and which the box was including as if it were
Manhattan. **83% of the untagged buildings (31,684 of 37,992) were New Jersey**, not an NYC
under-tagging problem at all, and no amount of joining NYC's own data was ever going to find
heights for buildings that aren't in NYC.

Flagged to Rajan rather than assumed either way (AC ledger only stated "~0" — silently deciding
whether removing ~31k rendered buildings from a "New York City" piece was in scope for a
height-join ticket felt like the wrong call to make alone). Chose to fix the bbox now. Used the
DOITT fetch itself as ground truth rather than eyeballing a corrected rectangle: binned the same
~265k footprints by 0.02° latitude, took each band's real empirical minimum longitude minus a
~180 m margin (so no real riverside structure — piers, Hudson River Park pavilions — gets
clipped), and replaced the one rectangle with 9 stacked ones following Manhattan's actual west
edge. East edge (-73.907, into the Bronx/Queens across the East River) and the Brooklyn waterfront
bbox untouched — DOITT covers every other borough, so nothing there indicated a similar leak.

Result, full rebuild: 197,572 → 160,721 buildings (the New Jersey ones gone), height source
98% tagged / 1% levels / 1% NYC Open Data / **0.4% defaulted** (was 19%; the residual is real
outer-borough buildings DOITT itself doesn't have a height for), HIGH payload **10.1 MB** against
the 32 MB gate (down from 11.46, since the join adds real per-building data but the bbox fix
removes far more raw geometry than that adds). `06_validate.py` passes; structure-exclusion count
on the route-vs-terrain check unaffected (buildings aren't part of that check). EBC and UTMB
untouched — this stage only runs for a route with a building pipeline, which today is only NYC.

## 2026-08-24 · §11 (`public/_headers`) · security headers added, and the missing `/nyc/` cache rules

§11 specifies `_headers` as a caching file only — `/assets/*` and `/decoders/*` immutable, `/`
must-revalidate — and says nothing about security headers, because the spec was written for a
site with no backend, no auth and no cookies, where the classic reasons for them don't apply.
A full security audit (`SECURITY-AUDIT.md`, this date) confirmed that reasoning holds: no
reachable vulnerability, no secrets anywhere in the repo or its history, and all five `npm audit`
advisories traced to code that is either tree-shaken out of the bundle or build-time only. The
verdict was clear-to-ship.

Two things the audit found are still worth closing, and both are one file:

**Framing.** Nothing stopped any site `<iframe>`-ing the flythrough. The usual clickjacking
exploit doesn't apply — there is no button worth hijacking and no session to ride — but for a
portfolio piece whose whole point is attribution, being embeddable and passed off as someone
else's work is the version of this that actually costs something. `X-Frame-Options: DENY` plus
`frame-ancestors 'none'`.

**CSP.** Today the site loads *no* third-party JavaScript at all — `CF_BEACON_TOKEN` is empty,
so Rollup dead-code-eliminates the beacon entirely (`cloudflareinsights` appears zero times in
the bundle). A CSP therefore protects against nothing right now. It is here because it is far
cheaper to launch one against a build with no external scripts than to retrofit one later, and
because the beacon is the one thing that would change that. Note that STATUS.md records Web
Analytics as un-activatable on a `*.pages.dev` project, so that day may never come — this is
insurance, not a fix, and it was not treated as urgent.

**Shipped Report-Only, deliberately.** The audit verified the document, script, style, font and
fetch paths against this exact policy by serving the real `dist-all/` build under it. It could
*not* exercise the terrain loaders' WASM/worker path — in a headless browser the terrain load
never starts, with or without a CSP, so the environment rather than the policy was the limit.
The `worker-src blob:`, `'wasm-unsafe-eval'` and `img-src blob:` directives are therefore derived
from static analysis of the shipped bundle (4 × `WebAssembly.instantiate`, 2 × `new Worker`,
3 × `createObjectURL`, and zero `eval`/`new Function`) and are unproven at runtime. One run also
produced four `EvalError`s under the policy that did not reproduce across two byte-identical
re-runs with a violation collector attached; logged as Unconfirmed rather than suppressed.
Enforcing a policy on that evidence would risk a blank page for every visitor. Report-Only
cannot. Flipping the header name is a one-word change once a real browser scrolls both courses
with zero violations.

`Permissions-Policy` and `Cross-Origin-Opener-Policy` are enforcing — the app requests none of
those capabilities and opens no cross-origin windows, so neither can regress anything.
`X-Content-Type-Options` and `Referrer-Policy` were deliberately *not* added: Cloudflare Pages
already sets both on every response (verified live), and `Strict-Transport-Security` was left out
because the whole `.dev` TLD is HSTS-preloaded in browsers, making the header inert until a
custom domain exists.

**Separately, a plain bug fix in the same file.** `_headers` never grew `/nyc/` rules when the
third course landed — `scripts/build-all.mjs` lists three courses, this file covered two. Live
consequence: `/nyc/assets/index-*.js` served `max-age=0, must-revalidate` where `/ebc/`'s served
`immutable`, so every NYC visitor re-validated a content-hashed bundle on every page view. That
is exactly the failure this file's own header comment says it exists to prevent. Added
`/nyc/assets/*` and `/nyc/`.

## 2026-08-30 · §11 (SEO/meta) · `sitemap.xml` added, against the spec's "unnecessary", plus a real `404.html`
§11's checklist line reads `robots.txt` allow all; `sitemap` unnecessary (single URL)`. That
parenthesis was the whole argument, and it stopped being true when the showcase grew a hub and
three courses: there are four documents now, each with its own self-referential canonical, and
nothing pointed a crawler at the other three. `public/sitemap.xml` lists exactly those four, and
`robots.txt` gains the absolute `Sitemap:` line the protocol requires. The spec's reasoning is
honoured rather than overridden; only its premise changed.

`public/404.html` is the same shape of fix for a defect the security audit logged but left open:
with no top-level 404 page and no `_redirects`, Cloudflare Pages assumes an SPA and answers every
unmatched path with the hub HTML at **HTTP 200**. Nothing 404s. That is why the pre-launch audit
found `/og/og-image-utmb.jpg` "returning 200" while the file did not exist: a soft-404 serving
HTML is indistinguishable from a hit if you only read the status code, and it masked a genuine
launch blocker until the response was checked by `content-type`. Pages resolves real assets before
it looks for a 404 page, so `/`, `/ebc/`, `/utmb/` and `/nyc/` are untouched.

Deliberately not done: **the CSP stays Report-Only.** The audit's flip condition was "zero
violations on a real browser", and a full-scroll check today found a real one — Cloudflare
edge-injects its Web Analytics beacon (`static.cloudflareinsights.com`, RUM POST to
`cloudflareinsights.com/cdn-cgi/rum`) into all four pages, which the old policy blocked on
`script-src` and `connect-src`. Both origins are now in the policy so the flip is possible later,
but flipping on launch eve would have silently killed the site's only analytics. Note this
corrects the 2026-08-07 D-25 entry above: that entry concluded "the demo is unmeasured", and it is
not. Route 1 of the two it lists (Pages auto-injection) is evidently already enabled in the
dashboard, so `CF_BEACON_TOKEN` must stay empty or the page would count twice, exactly as that
entry warned.

## 2026-08-31 · §10 (SEO/OG) · share images renamed `-v2` to defeat platform caches; `public/*.md` no longer deploys
The three share cards were corrected on launch morning (EBC swapped to the daylight crop so it
stops reading as the UTMB card, the macOS pointer patched out of the UTMB one, NYC graded). The
corrected files went live and the origin served them, and **LinkedIn's Post Inspector still
returned the old cards.** That is not a deploy failure. LinkedIn, X, Slack and Facebook cache a
share image against its **URL** for days, independently of re-scraping the page: a re-scrape
refreshes the page's tags, not an image asset already fetched for that URL. The first versions had
been served for several hours, which was long enough for every platform that saw them to cache
them.

So the URL had to change, not just the bytes. All three are renamed with a `-v2` suffix, carried
through `index.html`, `hub/index.html`, `src/data/meta.ts` and the `routeMetaPlugin` needle in
`vite.config.ts`. A new path was chosen over a `?v=` query string because a distinct path is
unambiguous to every scraper while query handling varies between them. **Re-cutting these in
future means bumping the suffix in the same commit, not overwriting the file** — overwriting is
precisely the failure this suffix exists to prevent, and `routeMetaPlugin` throws at build time if
the needle and `index.html` drift, which is the intended tripwire.

Found while verifying the rename: **`public/og/README.md` was being served publicly** at
`/og/README.md` as real `text/markdown`, because `scripts/build-all.mjs` copies `public/` verbatim
to the deploy root. Internal capture steps and design reasoning, readable by anyone, on the day the
site gets its most attention. No secret in it, but nothing that belongs on the public site either.
The copy step now filters `.md` by extension rather than by path, so the next README dropped beside
an asset does not repeat it. Nothing else in `public/` is markdown, so no asset moved and no
reference had to change.

Historical references to `public/og/README.md` elsewhere in this log and in STATUS.md's archive
still point at the same file in the repo; only its publication changed, not its location.

## 2026-08-31 · §11 (`public/_headers`) · CSP flipped to enforcing; AI-crawler rules added to robots.txt
The 2026-08-24 entry shipped the CSP Report-Only because the terrain loaders' WASM/worker path
could not be exercised in a headless browser, and enforcing on static analysis alone risked a blank
page. That gap is now closed by runtime evidence rather than by more static analysis: `dist-all/`
was served from a local server sending the exact production policy as an **enforcing** header, and
`/ebc/` and `/nyc/` both booted, rendered terrain, and computed their real figures (62.4 km,
5,528 m ascent, 5,481 m max) from runtime-fetched JSON. One such load exercises script-src,
connect-src, style-src, font-src, img-src, worker-src and the WASM path together.

Static analysis was extended to the gap the 08-24 entry actually left. The earlier sweep covered
the route bundles; it did not cover the two decoders fetched at runtime, which are the files the
WASM path depends on. Both `public/decoders/basis/basis_transcoder.js` and
`public/decoders/meshopt_decoder.module.js` contain zero `eval(` and zero `new Function`, so
`'wasm-unsafe-eval'` really is the only relaxation needed and `'unsafe-eval'` is not.

**The one honest caveat**, recorded so nobody mistakes it for a clean bill: every EvalError
observed during this work came from browser-automation tooling injecting eval into the page, not
from the site. The hub, a static page with no 3D, throws the identical error under the same
tooling, and that tooling cannot run under an enforcing policy at all. So the final confirmation
is a human with DevTools open, and it stays on the checklist. Rollback is one edit: rename the
header back to `Content-Security-Policy-Report-Only`.

`robots.txt` gains Disallow rules for the named AI training and content-ingest crawlers, while
search engines and every unfurl scraper (LinkedInBot, Twitterbot, facebookexternalhit, Slackbot)
stay allowed, since the launch depends on both indexing and link previews. `Google-Extended` is
the AI-training token and does not affect Search. Two limits are written into the file itself
rather than left implied: robots.txt is voluntary and stops nothing that ignores it, and it cannot
protect the JavaScript, tiles or imagery, which every visitor's browser fetches by definition.
The controls that do work are elsewhere and already hold: no secrets in the bundle, no source maps
published, no markdown deployed, and the private repo private.

## 2026-08-31 · §5 (pinned deps) · build-time rewrite of a vendored string-eval sink, so §11's CSP can enforce
The CSP flip earlier today was reverted within hours because Safari reported `EvalError` on
`/ebc/` and `/utmb/`. The cause was a **bare `Function("return this")()`** with no `new`, from
lodash's global detection `freeGlobal || freeSelf || Function("return this")()`, vendored inside
`@theatre/core` and `@theatre/dataverse`. The sweep that cleared the flip grepped for `eval(` and
`new Function` and never for a bare `Function(`, and the live check passed because that idiom
short-circuits wherever `self` satisfies the second operand, which is most browsers. Safari
reaches the fallback. **A sink on a conditional path cannot be cleared by testing one browser.**

Rather than widen the policy or drop the dependency, the sink is removed at build time.
`stripStringEvalPlugin` in `vite.config.ts` rewrites `Function("return this")()` to `globalThis`
in `node_modules` sources, which is precisely the value that idiom exists to compute and which
every browser Vite targets already has.

Three alternatives were rejected. Adding `'unsafe-eval'` gives back most of what the CSP buys on a
site with no backend, auth or cookies, to keep one dead polyfill branch. Dropping Theatre.js is
not available: `@theatre/core` drives EBC's twelve authored camera shots (`CONFIG.CAM.mode:
'theatre'`), so removing it removes the EBC camera. Patching `node_modules` in place would not
survive an install and would violate §5's pinning, whereas a build-time transform leaves the
pinned dependency untouched and re-applies itself on every build.

The check is now enforced by the build rather than by anyone remembering it: the plugin's
`generateBundle` hook throws if any emitted chunk still matches a string-eval construct, so a
future dependency reintroducing one fails the build instead of silently shipping a bundle that
the enforced CSP would break in some browsers and not others.

Verified after the rewrite: zero `eval(`, `new Function` and bare `Function(` across **every** JS
file in the deploy tree, which is the three route bundles plus both decoders, and separately in
Cloudflare's third-party `beacon.min.js`, checked because it is script we do not build. `dist-all/`
was then served locally under the exact production policy as an enforcing header and `/ebc/`
booted, streamed its 6.2 MB payload and rendered terrain with the HUD computing live figures.

One methodological note worth keeping. Browser-automation tooling injects `eval` into the page and
therefore throws `EvalError` under any enforcing policy, which made the site look guilty both
times. The control that settles it is `404.html`, which contains no JavaScript at all and throws
the identical errors under the same tooling. Run that control before blaming the app.

## 2026-08-31 · §11 (`public/_headers`) · CORRECTS the two entries above: WebKit needs `'unsafe-eval'` for WebAssembly
Both earlier diagnoses today were wrong, and the entries above should be read with this one.

**The actual cause.** WebKit does not honour `'wasm-unsafe-eval'`. It treats WebAssembly
compilation as string evaluation and accepts only `'unsafe-eval'`; its console message enumerates
"'unsafe-eval' or 'trusted-types-eval'" and never names the narrow keyword. The terrain and
texture decoders are WASM, and `WebAssembly.instantiate` returns a promise, which is why the
symptom was four **unhandled promise rejections** rather than a plain error. Four is exactly the
number of `WebAssembly.instantiate` calls in the bundle, and that count is what identified it.

**Why this mattered more than the console noise suggested.** iOS Safari is WebKit. An enforcing
policy without `'unsafe-eval'` therefore fails texture decoding on **every iPhone**, which is the
device the fps claim was signed off on and the majority of the traffic a social launch sends. The
`[terrain] texture` line reported alongside the EvalErrors was not noise: it is a `console.error`
in a `.catch`, i.e. a texture that actually failed to decode.

**The fix** is `script-src 'self' 'wasm-unsafe-eval' 'unsafe-eval' https://static.cloudflareinsights.com`.
Both keywords are kept: the narrow one is correct and sufficient for Chromium and Firefox, the
broad one is what WebKit requires for the same work.

**What it costs.** `script-src` no longer blocks string evaluation. Every other directive still
enforces, and on this site those carry the weight: `default-src 'self'`, `connect-src` pinned to
this origin plus the analytics beacon, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`,
`frame-ancestors 'none'`. There is no backend, no auth, no cookies and no user input, and the audit
found zero DOM-XSS sinks, so there is no path by which attacker-controlled text reaches an
evaluator. Enforcing with `'unsafe-eval'` is strictly better than the Report-Only state it replaces.

**`stripStringEvalPlugin` stays** even though it did not fix this. The bare `Function("return this")()`
it removes was a real sink that a too-narrow grep had missed, and its `generateBundle` assertion
fails the build if any string-eval construct reappears. It was a correct change aimed at the wrong
bug.

**Method note, the reason two diagnoses were wrong.** A local check in one engine proves nothing
about a policy keyword that engines implement differently, and "the bundle greps clean" does not
mean "the policy is satisfied" when the browser disagrees about what counts as eval. The signal
that finally worked was matching the error *count* to a specific API call, not more grepping.

## 2026-08-31 · §4 (design tokens) · `--ink-60` raised to 0.64, hub opacities to 0.54, for WCAG AA
§4 pins `--ink-60: rgba(28,27,23,.6)` (ARCHITECTURE.md:145). It ships at **0.64**.

Lighthouse on a real GPU browser, run against the deployed site on launch eve, returned
**accessibility 92 on all four URLs**, not the 100 recorded in STATUS.md from the headless
software-GL run. Best-practices and SEO were 100 everywhere, as before. The single failing audit
was `color-contrast` (weight 7), and it was three genuinely distinct problems:

- **Hub, `.mark span`** at `opacity: 0.5` gives 4.22:1 on `--ink`. Now 0.54, which is 4.69:1.
- **Hub, `.colophon-note`** at `opacity: 0.45` gives 3.71:1 at 12px, the worst on the site.
  Now 0.54, 4.69:1.
- **`--ink-60` at 0.6** gives 4.14:1 over `--paper`. Every element the audit flagged for it is in
  the **no-WebGL2 fallback page** (`.fallback-note`, `.fallback-stop-kicker`,
  `.fallback-stop-elev`), at 11 to 15px where AA requires 4.5:1. Now 0.64, 4.91:1.

Why the token moved rather than the three call sites: the ratio is a property of the token over
`--paper`, so overriding it per element would leave the same defect waiting behind every future
use at body size. The three passing uses elsewhere pass only because they are large text, which
AA scores against 3:1. Raising the token fixes the class rather than the instances, and 0.6 to
0.64 is not perceptible.

Two things worth recording about how this was found, because both nearly hid it:

1. **The 100/100/100 in STATUS.md was measured in a software-GL headless browser and was wrong
   about accessibility.** It is a real environment difference, not a flaky run: every one of the
   five reports says 92. Re-run a11y on a real browser before quoting it.
2. **Chrome on Rajan's Mac reported WebGL2 unavailable**, so `/ebc/`, `/utmb/` and `/nyc/` served
   the fallback page there and Lighthouse audited *that*, while the same URLs scored 100 on
   Windows Chrome where the real pages rendered. That is why the fallback's contrast bugs surfaced
   at all: nothing else had ever audited that page. The fallback is what a visitor without WebGL2
   sees, so these were real user-facing failures and not artifacts.

## 2026-09-26 · §7 (pipeline, Python) · `scipy` 1.15.0 → 1.16.0 after the move to a macOS 27 Mac

The repo moved to a new Mac on macOS 27 (Darwin 27.0, arm64). There, every scipy 1.15.x wheel
fails to import: dyld rejects the compiled extensions (`section '__DATA/__thread_bss' has a
zero-fill section type, but offset field is not zero`). This takes down all of `scipy.ndimage`,
`scipy.signal` and `scipy.spatial`, which means 02/03/07, `gen_camera_baseline.py`, and
`06_validate.py`'s route-vs-terrain check. 1.15.3 fails the same way. **1.16.0**, the nearest
release that loads, is the new pin (§0 rule 2, nearest available). numpy stays at 2.2.1.

Checked for output drift by regenerating `route.json` and `profile.json` for all three routes
into a scratch dir (`02_route.py --assets-dir`) and byte-comparing them to the committed files.
EBC and UTMB came out **identical**. NYC's only difference is `totals.ascent`, in the last float
digit (238.37395211203682 → …685, 3e-14 m); every position, distance and waypoint is unchanged.
Committed assets were therefore left alone. With numpy available, `06_validate.py` passes on all
three routes, including the terrain check (max vertical error: EBC 6.48 m, UTMB 5.87 m, NYC 2.64 m).

Also: Python 3.13 now comes from `uv` (3.13.15) rather than the python.org framework build, and
Node 20 from nvm (`.nvmrc` added, since this Mac's nvm default is 22). No npm pin changed:
`npm ci` from the lockfile.

## 2026-09-26 · repo hygiene · completed session prompts moved to `docs/archive/`; dead code removed

A redundancy pass, run against a graphify code graph plus grep verification of every candidate.
**Moved** to `docs/archive/`, content unchanged: `M7-M8-SESSION-PROMPT.md`,
`LAUNCH-ASSETS-PROMPT.md`, `LAUNCH-PLAYBOOK-PROMPT.md`, `SECURITY-REVIEW-PROMPT.md`. All four are
one-shot prompts whose work is done. Earlier entries in this file that name them by bare filename
now refer to `docs/archive/<name>` (this file is append-only, so they are not rewritten).
References in STATUS.md, LAUNCH-*.md, PROJECT.yaml and .gitignore were updated.

**Removed, zero references anywhere:**
- `disposeTextures` (lib/loaders.ts), `tierSettings` (lib/quality.ts), `trackHeightVh` (lib/scroll.ts).
- `.boot-note` / `.boot-error` CSS (replaced by `ui/Fallback.tsx`).
- `route_config.add_route_arg` (every stage selects the route via `EBC_ROUTE`) and three unused
  imports in `01_fetch_dem.py`.
- `pipeline/anchors_UTMB.json`: the Overpass anchor export from before UTMB switched to the
  official course track (`route_track_UTMB.geojson`).

**Kept deliberately:** `CONFIG.INTRO_P` / `OUTRO_P` are unused by the code, but §8.9 lists them in
the spec's config excerpt. `viewer.html` / `seamcheck.html` are sanctioned dev harnesses (entry
above). `bilinear_sample` stays duplicated in 02/03: it is three lines, the two copies must stay
identical (§7.7), and hoisting it into `route_config` would pull scipy into the stdlib-only
validate gate.

## 2026-11-10 · route shell · `/utmb/` and `/nyc/` shipped EBC's pre-JS title stack and `<noscript>` text

Found while tracing a Lighthouse LCP gap (STATUS.md, 2026-11-10). `routeMetaPlugin` substituted
the `<title>`, description, canonical and OG tags per route, but its own doc comment listed the
boot markup as part of "the one shared shell", so `index.html`'s `#boot` block and `<noscript>`
line stayed EBC's on every build. Confirmed on the live site: both routes served
"A SCROLL EXPEDITION — KHUMBU, NEPAL / Everest Base Camp / Lukla → Base Camp · 62 km" until the
bundle ran and React's Loader replaced it, and with JavaScript off both described the EBC trek.

**Fix:** `RouteMeta` gains `intro` (each route's own `INTRO`), and the plugin substitutes the three
boot strings and the `<noscript>` block. The non-EBC `<noscript>` reuses `INTRO.title` and
`INTRO.sub` verbatim ("This experience requires JavaScript. <title>: <sub>.") so no new copy was
authored; EBC keeps its itinerary sentence. A guard throws if "Everest" or "Khumbu" survives in a
non-EBC `index.html`; shown red on a seeded mutation (h1 substitution removed) and restored.

**Verified from `build:all` output:** `/utmb/` and `/nyc/` carry their own strings, zero "Everest"
occurrences in either; EBC's `index.html` is identical to the live page apart from Cloudflare's
injected beacon; bundles unchanged at 432.78 / 434.13 / 433.28 KB gz.

**What this did not fix, measured:** the mobile LCP gap. Lighthouse run locally against this build
and against a baseline with the old markup names the same LCP element in both
(`section.intro > h1.intro-title`), with no score change. The intro title is still a larger paint
than the boot and Loader titles, which sit inside 32 px of padding that `.intro` does not have, so
it remains the LCP candidate and still waits for the loader to clear. Closing that means making the
two title boxes the same size on narrow screens, which is a layout change to the intro and
therefore Rajan's call. Local scores (57, uncompressed `http.server`) are not comparable to the
live figures and are not recorded as such.

## 2026-11-10 · process · CLAUDE.md rewritten for ticket work (departs from §16.2's verbatim text)

§16.2 says to create CLAUDE.md verbatim at M0. That text describes a build in progress: "you are
executing ONE milestone", branch `m<n>-<slug>`, PR titled `M<n>`, and "if you are not that model
tier, say so and stop" against §16.1's table. Every milestone is closed, §16.1 names only sonnet
and opus, and a session opened on any other tier had an instruction it could neither follow nor
sensibly obey. Rewritten at Rajan's request. Hard rules are unchanged in substance.

**What changed:** the session ritual is per ticket, not per milestone; the doc map says how much
of each file to read (STATUS.md above `## Archive`, DEVIATIONS.md by grep only); commands gain
`build:all`, the route variable and the nvm line; merging is named as deploying; a short
"Measuring" section records three things this session paid for (fallback page under software GL,
local Lighthouse not comparable to live, payloads printed into the session); model policy defers
to the global tiering and delegates downward instead of stopping.

**Why the read limits:** STATUS.md is 48 KB, of which the current-state section is 12 KB, and this
file is 125 KB. The old step 2 ("read ... DEVIATIONS.md") asked for all of it every session.

## 2026-11-10 · intro · `.intro` gains the loader's 32 px gutter (layout change, Rajan's verdict pending)

On a phone the intro's kicker, title and subtitle sat flush against the left screen edge, and
EBC's one-line title ran off the right. `.loader` has `padding: calc(var(--u) * 4)`; `.intro`
had none, so the title stack jumped 32 px left as the loader crossfaded into the flight. One
line added to `.intro`. Above 964 px the 900 px max-width governs and nothing moves.

**Visible consequence:** at 412 px EBC's title now wraps to two lines ("Everest Base / Camp"),
matching how the loader already set it. UTMB and NYC were already two lines.

**This was also tested as an LCP fix and it is not one.** The hypothesis was that equal title
boxes would stop the intro `<h1>` registering as a later, larger paint. Measured with
`scripts/lighthouse.mjs` against local builds of `main` and this branch, three runs per route:
the LCP element is still `section.intro > h1.intro-title` on UTMB and NYC, and on EBC it moved
*to* the intro title from the loader's. So the mobile LCP on `/utmb/` and `/nyc/` (5.0 s and
4.4 s live) is a property of the design, where the title lands after the terrain loads, and not
a box-size accident. Not pursued further.

**Not checked:** the reduced-motion chapter path, which reuses `.intro` and inherits the padding.
