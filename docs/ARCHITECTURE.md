# ARCHITECTURE — "Everest Base Camp: A Scroll Expedition"

**Project:** 3D travel flythrough demo (idea #7, P1) · **Doc status:** Execution-ready, all decisions locked
**Author of record:** Rajan Agarwal · **Prepared:** 2026-08-05
**Read this with:** `project-brief-3d-flythrough.md` (business context; this doc is the build spec)

## 0. How to use this document (instructions to the executing model)

This document makes every design decision so you don't have to. Rules of engagement:

1. **Do not add dependencies, upgrade major versions, or substitute libraries.** Versions in §5 are pinned deliberately (compat reasons documented). If a pinned version is unpublishable/yanked, pin the nearest patch and note it in `DEVIATIONS.md`.
2. **Do not invent design.** Colors, type, spacing, motion curves are specified in §4. If something isn't specified, derive it from the nearest specified token; log it in `DEVIATIONS.md`.
3. **Work milestone by milestone (§12), in order.** Each milestone has acceptance criteria (ACs). Do not start milestone N+1 until N's ACs pass. One milestone ≈ one working session.
4. **All tunable numbers live in `src/config.ts`** (§8.9). Never hardcode a tunable inline.
5. **Budget gates are hard** (§9). `pipeline/06_validate.py` must pass before any deploy.
6. Anything marked **[HUMAN]** requires Rajan (camera keyframing taste passes, final copy sign-off, domain). Prepare the harness, then stop and hand off.
7. Non-goals (from the brief) still apply: no accounts, no CMS, no multi-trek library, no GPX upload, no city variant.
8. **Session ritual (§15.3) is mandatory.** Start every session by reading this file's §0 + the current milestone + `STATUS.md` + `DEVIATIONS.md`; end every session by updating `STATUS.md` and committing. Never rely on chat history — the repo is the only memory.

---

## 1. Decision log (all LOCKED)

| # | Decision | Choice | Rationale (condensed) |
|---|----------|--------|----------------------|
| D-01 | Demo trek | **Everest Base Camp (Lukla → EBC + Kala Patthar epilogue)** | §2 scoring; buyers sell this exact product |
| D-02 | React / R3F line | **React 18.3 + R3F v8 + drei 9.x (pinned)** | `@theatre/r3f` targets R3F v8; v9/React-19 ecosystem friction is documented; demo doesn't need React 19 |
| D-03 | Camera authoring | **Theatre.js 0.7 — studio dev-only, state JSON committed, `@theatre/core` playback in prod** | Brief locked Theatre; this is the safe integration shape |
| D-04 | Terrain strategy | **Pre-baked chunked meshes (offline pipeline), NOT runtime tile streaming from map services** | Camera path is known; baking gives perf, zero API keys, zero runtime licensing exposure |
| D-05 | DEM source | **Copernicus GLO-30** via AWS Open Data bucket (OpenTopography API as fallback) | Free incl. commercial w/ attribution; best Himalaya quality of the free DEMs; SRTM has voids there |
| D-06 | Imagery source | **Raw Sentinel-2 L2A** (Copernicus, via Element84 earth-search STAC on AWS), self-mosaicked and graded | EOX "Sentinel-2 cloudless" rendered tiles are **CC-BY-NC** → banned for this commercial demo. Raw Sentinel data is free incl. commercial with attribution |
| D-07 | Route geometry | **OSM-derived trail** (Overpass extract, hand-cleaned once) | ODbL-safe with attribution; EBC trail is excellently mapped; random GPX downloads have murky licenses. Route math moves offline into the Python pipeline (replaces the brief's runtime togeojson/turf — same outputs, zero runtime cost) |
| D-08 | Mesh compression | **meshopt (gltfpack)**, not Draco | One decoder instead of two; gltfpack also does simplification. Deviation from brief's "Draco, KTX2, meshopt" list — brief listed the toolbox, we pick two of three |
| D-09 | Texture compression | **KTX2 / ETC1S (basisu)**, per-tier resolutions (2048/1024) | GPU-resident, small downloads; ETC1S artifacts acceptable on natural imagery |
| D-10 | Lighting | **Fully baked** (hillshade multiplied into albedo in pipeline); unlit materials + injected height-fog shader | No runtime lights = the single biggest mobile perf win available |
| D-11 | Scroll | **Lenis + one master GSAP timeline, ScrollTrigger scrub on a 1600vh track** | Single source of truth for progress; cards positioned as tweens on the master timeline |
| D-12 | State | **zustand v4, transient subscriptions** (no per-frame React renders) | Minimal; R3F-idiomatic |
| D-13 | Styling | **Vanilla CSS + custom properties. No Tailwind, no CSS-in-JS** | Tiny UI surface; craft site; full control of type/hairlines |
| D-14 | Build tool | **Vite 5, TypeScript strict** | Boring, fast, executor-friendly |
| D-15 | Deploy | **Cloudflare Pages** (free unlimited static bandwidth) + GitHub Actions | ~25MB of assets × viral traffic would eat Vercel's 100GB free tier |
| D-16 | Fonts | **Instrument Serif (display) · Archivo (UI) · IBM Plex Mono (data)** — self-hosted woff2, subset | §4; Inter explicitly banned by owner |
| D-17 | Aesthetic | **"Expedition dossier"**: naturalistic cold-daylight terrain + archival survey-document UI (§4) | Owner requires stated direction; anti AI-default |
| D-18 | Waypoint count | **5 story waypoints + intro + outro** (brief allows 3–5) | Pacing math in §3 |
| D-19 | Local CRS | **EPSG:32645 (UTM 45N)**, meters; origin at route centroid; three.js x=East, y=Up, z=South | All route/terrain math in one metric frame |
| D-20 | Elevation profile | **Inline SVG**, precomputed polyline, transient marker updates, click/drag-to-seek | §8.8 |
| D-21 | HUD data source | Progress → distance-along-route → interpolated altitude/day (the "hiker", not the camera) | Camera roams; the story position is the route |
| D-22 | Route reveal | Line2 (fat lines) with `instanceCount` draw-range reveal | No custom shader needed, cheap |
| D-23 | Quality tiers | 3 tiers (HIGH/MED/LOW), boot heuristic + drei PerformanceMonitor migration | §9.2 |
| D-24 | No-WebGL / reduced-motion fallbacks | Static poster + itinerary text; chaptered navigation | §10 |
| D-25 | Analytics | Cloudflare Web Analytics (cookieless) | It's a portfolio/sales asset — measure it, no banner needed |
| D-26 | GSAP licensing | GSAP is fully free (incl. formerly-paid plugins) since the Webflow acquisition — verify `gsap@3.13+` at M0 | Removes old licensing concern |
| D-27 | Sun azimuth for baked hillshade | **315° cartographic convention, elevation 45°** | Reads "correct" to the eye on maps; physically-accurate south sun makes Himalayan north slopes read inverted |
| D-28 | Audio | **None in v1** | Scope control; autoplay policies make it low-value |

---

## 2. Trek selection (decision D-01)

Candidates scored 1–5 against weighted criteria.

| Criterion (weight) | EBC | Annapurna Circuit | Annapurna BC | Manaslu Circuit | Kashmir Great Lakes |
|---|---|---|---|---|---|
| Buyer relevance — do target operators sell it? (×3) | 5 | 4 | 3 | 2 | 1 |
| Global name recognition (×3) | 5 | 3 | 3 | 2 | 1 |
| Terrain drama at 30m DEM (×2) | 5 | 4 | 4 | 4 | 3 |
| Route/data availability, OSM quality (×2) | 5 | 4 | 4 | 3 | 2 |
| Narrative arc for scroll (clear start→climax) (×1) | 5 | 3 | 4 | 3 | 3 |
| Length manageable in one camera path (×1) | 4 | 2 | 5 | 3 | 4 |
| **Weighted total (max 60)** | **59** | **42** | **43** | **33** | **24** |

**Winner: Everest Base Camp.** "Everest" is the single best SEO/social hook available in adventure travel. The Khumbu's vertical relief (2,860m → 8,849m within the visible corridor) is the most forgiving possible terrain for a 30m DEM — the drama is in the macro-relief, not micro-detail.

Runner-up notes: Annapurna Circuit loses on name recognition and is ~2.5× longer (pacing + asset weight). ABC is a fine second demo later; it shares this pipeline.

### 2.1 Route definition

Lukla → Phakding → Namche Bazaar → Tengboche → Dingboche → Thukla → Lobuche → Gorak Shep → EBC, with a Kala Patthar viewpoint epilogue. ~62 km one way, ~6,000 m cumulative ascent (pipeline computes exact figures; use computed values everywhere, these are estimates for planning).

Anchor coordinates (WGS84, approximate — pipeline snaps to OSM trail):

| Point | Lat | Lon | Elev (m) | Itinerary day |
|---|---|---|---|---|
| Lukla (Tenzing–Hillary airstrip) | 27.6869 | 86.7314 | 2,860 | 1 |
| Phakding | 27.7440 | 86.7120 | 2,610 | 1 |
| Namche Bazaar | 27.8069 | 86.7140 | 3,440 | 2 (+3 acclim.) |
| Tengboche Monastery | 27.8362 | 86.7645 | 3,867 | 4 |
| Dingboche | 27.8925 | 86.8314 | 4,410 | 5 (+6 acclim.) |
| Thukla Pass memorials | 27.9226 | 86.8365 | 4,830 | 7 |
| Lobuche | 27.9481 | 86.8100 | 4,940 | 7 |
| Gorak Shep | 27.9808 | 86.8285 | 5,164 | 8 |
| **Everest Base Camp** | 27.9997 | 86.8528 | **5,364** | 8 |
| Kala Patthar (epilogue viewpoint) | 27.9959 | 86.8285 | 5,545 | 9 |

### 2.2 Geographic extents (config constants)

- **Corridor bbox** (L0/L1 terrain): lon 86.62 → 86.98, lat 27.62 → 28.06 (includes Everest–Lhotse–Nuptse massif and Ama Dablam as backdrop).
- **Ring bbox** (L2 horizon terrain): lon 86.50 → 87.10, lat 27.50 → 28.15.
- **DEM tiles needed** (Copernicus GLO-30, 1°×1°): `N27_E086`, `N27_E087`, `N28_E086`, `N28_E087`.
- Local origin: route centroid in EPSG:32645, snapped to whole meters; stored in `assets/manifest.json` (§7.6).
---

## 3. The experience script (scene-by-scene)

Total scroll track: **1600vh** (`CONFIG.SCROLL_VH`). Theatre sequence length: **100 units**; `sequence.position = progress × 100`. Progress `p` runs 0→1 over the track. The "hiker" position is `d = p_route × totalDist` where `p_route` remaps p over [0.06, 0.94] (intro/outro dead zones hold the camera).

| p range | Beat | Camera behavior (M4 shot list ref) | UI |
|---|---|---|---|
| 0.00–0.06 | **Intro / title** | S1: high hold above Lukla valley, slow drift; Dudh Koshi valley leading north | Title stack + scroll cue; HUD fades in at 0.05 |
| 0.06–0.16 | Lukla → Phakding | S2: descend to ~250m AGL, follow river valley | **WP1 card (Lukla)** in 0.07–0.13 |
| 0.16–0.28 | Climb to Namche | S3: rising follow, then S4: helicopter arc revealing the Namche amphitheatre bowl | **WP2 card (Namche)** 0.21–0.27 |
| 0.28–0.40 | Namche → Tengboche | S5: ridge-line traverse, first Everest/Lhotse/Ama Dablam panorama — camera yaws to frame it | **WP3 card (Tengboche)** 0.33–0.39 |
| 0.40–0.55 | Tengboche → Dingboche | S6: valley narrows; altitude gain visible; treeline dies | Altitude HUD becomes the protagonist (digits roll fast) |
| 0.55–0.68 | Dingboche → Thukla → Lobuche | S7: slow, heavy pacing (matches altitude); S8: pass over Thukla memorials, brief hold | **WP4 card (Thukla memorials)** 0.60–0.66 |
| 0.68–0.82 | Lobuche → Gorak Shep | S9: Khumbu glacier moraine, camera low (~180m AGL) over rubble field | — (let the terrain speak) |
| 0.82–0.94 | Gorak Shep → **EBC** | S10: final approach; S11: slow 270° orbit around EBC with Khumbu Icefall behind | **WP5 card (EBC)** 0.86–0.93 |
| 0.94–1.00 | **Epilogue / outro** | S12: pull up + back to Kala Patthar vantage; wide hold on Everest massif; slow zoom-out | Outro: stats, CTA, attribution, replay |

Pacing rule: **scroll distance per route-km is not constant** — the p↔d remap uses an eased curve (`CONFIG.ROUTE_EASING` control points) so lower valley sections cover route-km quickly and the final Lobuche→EBC stretch is slow. Executor: implement as monotonic piecewise-linear map over the table above, smoothed with Catmull-Rom.

### 3.1 Waypoint content (final copy draft — [HUMAN] may polish, structure is locked)

Card structure: kicker (mono) · title (serif) · 2–3 sentence body · one stat row.

1. **WP1 — Lukla, 2,860 m — "The runway at the edge"** · Body: One of the world's most demanding airstrips — 527 m long, 12% gradient, carved into the mountainside in 1964 under Edmund Hillary's direction. Every EBC expedition begins with this landing. · Stats: `DAY 01 · 2,860 M · KM 0`
2. **WP2 — Namche Bazaar, 3,440 m — "The Sherpa capital"** · Body: A natural amphitheatre of stone houses stacked into the hillside, Namche has been the Khumbu's trading hub for centuries. Trekkers pause here two nights — altitude now sets the schedule. · Stats: `DAY 02–03 · 3,440 M · KM 19`
3. **WP3 — Tengboche, 3,867 m — "The monastery panorama"** · Body: The Khumbu's most important monastery, rebuilt twice — after the 1934 earthquake and the 1989 fire. From its courtyard: Everest, Lhotse, Nuptse and Ama Dablam in a single sweep. · Stats: `DAY 04 · 3,867 M · KM 29`
4. **WP4 — Thukla Pass, 4,830 m — "The memorials"** · Body: A ridge of stone chortens honoring climbers who never came home, Scott Fischer and Babu Chiri Sherpa among them. Above the treeline now; every breath carries half the oxygen of sea level. · Stats: `DAY 07 · 4,830 M · KM 48`
5. **WP5 — Everest Base Camp, 5,364 m — "The tent city on the glacier"** · Body: Each spring a temporary city rises on the moving ice of the Khumbu Glacier, staging ground for the Icefall and the summit 3.5 vertical kilometres above. This is where the trek ends and mountaineering begins. · Stats: `DAY 08 · 5,364 M · KM 62`

Intro copy: kicker `A SCROLL EXPEDITION — KHUMBU, NEPAL`; title `EVEREST BASE CAMP`; sub `Lukla → Base Camp · 62 km · 2,860 m → 5,364 m`; cue `SCROLL`.
Outro: computed stats grid (distance / cumulative ascent / days / max altitude), then: `Scroll-driven 3D flythroughs for treks, races and destinations — built as embeddable web experiences.` CTA button `WORK WITH ME` (mailto for v1) + LinkedIn + GitHub links + `REPLAY` + attribution block (§7.7).

---

## 4. Aesthetic direction (LOCKED — owner requires this stated)

**Direction: "Expedition dossier."** The 3D world is naturalistic and cold — post-monsoon Himalayan daylight, blue atmospheric haze, no stylized low-poly, no neon. The UI sits on top as an **archival survey document**: bone-paper panels, ink text, hairline rules, one signal-orange accent reserved exclusively for the route and current-position markers. Think Swisstopo map sheet meets expedition logbook, not SaaS landing page. Explicitly banned: purple/violet anywhere, gradients on UI surfaces, rounded corners > 2px, soft/blurred drop shadows, Inter/Roboto/system-default type, glassmorphism blur panels, emoji.

### 4.1 Tokens (`src/styles/tokens.css`)

```css
:root {
  /* color */
  --ink: #1C1B17;          /* primary text, rules */
  --ink-60: rgba(28,27,23,.6);
  --ink-15: rgba(28,27,23,.15);   /* hairlines */
  --paper: #F2EFE6;        /* card/panel surface */
  --paper-warm: #E9E4D6;   /* profile strip fill */
  --signal: #E8562A;       /* route, markers, CTA — nothing else */
  --haze: #C9D4DC;         /* atmosphere tie-in, on-scene text */
  --scene-ink: #EDEFF2;    /* light text over 3D scene (HUD) */
  /* type */
  --font-display: 'Instrument Serif', Georgia, serif;
  --font-ui: 'Archivo', Helvetica, Arial, sans-serif;
  --font-mono: 'IBM Plex Mono', ui-monospace, monospace;
  /* rhythm */
  --u: 8px;                /* spacing unit; margins/padding in multiples */
  --hairline: 1px solid var(--ink-15);
  --radius: 0;             /* corners are square. period. */
}
```

### 4.2 Type scale

| Role | Font / weight | Size (desktop → mobile) | Treatment |
|---|---|---|---|
| Hero title | Instrument Serif 400 | clamp(64px, 11vw, 168px) | tracking -0.01em, lh 0.92, small-caps NO — sentence case |
| Card title | Instrument Serif 400 | 30px → 24px | lh 1.05 |
| Kicker / labels | IBM Plex Mono 500 | 11px → 10px | uppercase, tracking +0.14em |
| Body | Archivo 400 | 15px → 14px | lh 1.55, max-width 34ch |
| HUD data | IBM Plex Mono 500 | 13px | tabular-nums, uppercase labels |
| Big stat numerals | Instrument Serif 400 | 44px → 32px | tabular feel via fixed-width digit spans |

Fonts self-hosted woff2, `latin` subset only, `font-display: swap`, preloaded in `<head>`. No CDN.

### 4.3 Surfaces & shadows

Cards: `--paper` bg, `border: var(--hairline)`, **no** border-radius, **no** box-shadow — separation from the scene comes from a 1px ink border + 90% opacity + the tonal contrast of paper-on-dark-terrain. A 2px `--signal` tick marks the card's top-left corner (24px wide). HUD text over scene gets `text-shadow: 0 1px 8px rgba(10,14,18,.55)` (legibility, not decoration) — this is the only shadow in the product.

### 4.4 Motion language

- Eases: reveals `expo.out`; exits `power2.in`; camera-linked UI `none` (scrub does the easing). Banned: bounce, elastic, back.
- Card enter (0.5s): `clip-path: inset(0 0 100% 0 → 0)` + `y: 12px → 0` + opacity. Exit 0.35s reverse. Staggers 40ms.
- Digits: altitude readout updates at 10Hz max with a 120ms roll (translateY digit column). No slot-machine spam.
- Route line reveals continuously with scroll (D-22). Hiker marker: 2s opacity pulse loop, ±15%.
- `prefers-reduced-motion`: §10.

---

## 5. Stack & pinned versions (D-02, D-03)

```json
"dependencies": {
  "react": "18.3.1", "react-dom": "18.3.1",
  "three": "0.169.0",
  "@react-three/fiber": "8.17.10",
  "@react-three/drei": "9.114.3",
  "@theatre/core": "0.7.2", "@theatre/r3f": "0.7.2",
  "gsap": "^3.13.0", "lenis": "^1.1.14",
  "zustand": "4.5.5"
},
"devDependencies": {
  "@theatre/studio": "0.7.2",
  "vite": "^5.4.0", "typescript": "^5.6.0", "@vitejs/plugin-react": "^4.3.0",
  "stats-gl": "^3.6.0"
}
```

- **Why pinned old-line React/R3F:** `@theatre/r3f` peer-targets R3F v8; Theatre.js has been effectively dormant, and R3F v9/React 19 introduced ecosystem friction. R3F v8 + drei 9 is the most battle-tested combo in existence and executor models generate it most reliably. The demo gains nothing from React 19. **Do not upgrade.**
- **Escape hatch (only if Theatre 0.7.2 breaks at M0 smoke test):** documented fallback in §8.5.1 — custom CatmullRom rail + JSON keyframes with an in-app dev editor. Do not take this path without the smoke test failing.
- `@theatre/studio` is imported **only** behind `if (import.meta.env.DEV)` dynamic import; production bundle must not contain it (verify in M7 with bundle analysis).
- At M0 run `npm view <pkg> versions` to confirm availability of each pin; nearest-patch substitutions go in `DEVIATIONS.md`.
- Decoders vendored locally in `public/decoders/`: `meshopt_decoder.module.js` (from meshoptimizer), `basis_transcoder.js/.wasm` (from three examples). No decoder CDN calls.

## 6. Repository structure

```
ebc-flythrough/
├── ARCHITECTURE.md              # this file
├── DEVIATIONS.md                # executor log of any spec deviations
├── STATUS.md                    # living execution state — the cross-session memory (§15.3)
├── pipeline/                    # offline data pipeline (run once, outputs committed to plain git — §15.2)
│   ├── README.md                # setup + run order
│   ├── requirements.txt         # rasterio, pyproj, numpy, scipy, shapely, pystac-client, requests, Pillow
│   ├── 01_fetch_dem.py
│   ├── 02_route.py
│   ├── 03_tiles.py
│   ├── 04_imagery.py
│   ├── 05_encode.sh             # gltfpack + basisu invocations
│   ├── 06_validate.py           # budget & integrity gate (run in CI)
│   └── work/                    # gitignored intermediates
├── public/
│   ├── assets/                  # pipeline outputs: *.glb, *.ktx2, manifest.json, route.json, profile.json
│   ├── decoders/                # meshopt + basis, vendored
│   ├── fonts/                   # subset woff2 ×3
│   └── og/                      # og-image.jpg, poster.jpg (fallback)
├── src/
│   ├── main.tsx  App.tsx  config.ts
│   ├── state/store.ts           # zustand: progress, tier, activeWaypoint, loadPhase
│   ├── lib/{scroll.ts, route.ts, quality.ts, loaders.ts, format.ts}
│   ├── scene/{Scene.tsx, Terrain.tsx, RouteLine.tsx, HikerMarker.tsx, Sky.tsx, CameraRig.tsx, fog.glsl.ts}
│   ├── theatre/{project.ts, flythrough.state.json}
│   ├── ui/{Overlay.tsx, Intro.tsx, Hud.tsx, WaypointCard.tsx, ElevationProfile.tsx, Outro.tsx, Loader.tsx, Fallback.tsx}
│   ├── data/waypoints.ts        # content from §3.1, typed
│   └── styles/{tokens.css, base.css, components.css}
├── index.html                   # meta/OG tags, font preloads, fallback <noscript>
└── .github/workflows/deploy.yml # build + validate + Cloudflare Pages
```
---

## 7. Offline data pipeline (runs on Rajan's Mac or CI; Python 3.11 + Node 20)

Everything heavy happens here, once. The app downloads only baked, compressed artifacts. Re-running the pipeline is deterministic (fixed scene IDs, fixed seeds).

### 7.1 `01_fetch_dem.py`
- Download the 4 Copernicus GLO-30 COG tiles (§2.2) from the AWS Open Data bucket `copernicus-dem-30m` (anonymous S3/HTTPS). Fallback: OpenTopography API `globaldem?demtype=COP30` (free key, put in `.env`, never committed).
- Merge → clip to ring bbox → reproject to EPSG:32645 at 30 m (`rasterio.warp`, bilinear) → `work/dem_utm.tif`.
- Also produce `work/hillshade.tif`: azimuth 315°, altitude 45° (D-27), vertical exaggeration 1.0.

### 7.2 `02_route.py`
- Input: `pipeline/route_source.geojson` — **[HUMAN, once, ~30 min]:** export the Lukla→EBC + Kala Patthar trail from OSM (Overpass query for the main trail ways; JOSM or overpass-turbo), visually check continuity, save. The exact query text is included in `pipeline/README.md`; the file is committed so the pipeline never needs the network for the route again.
- Process: stitch ways → single LineString → densify to 25 m spacing → snap elevations from `dem_utm.tif` (bilinear) → smooth elevation with Savitzky–Golay (window 11, order 2) → compute `cumDist`, total distance, cumulative ascent (3 m hysteresis threshold so DEM noise doesn't inflate gain).
- Outputs:
  - `public/assets/route.json` — `{ positions: Float32 triplets in local frame (x=E−E₀, y=elev, z=−(N−N₀)), cumDist: [...], totals: {dist, ascent, days: 8} }` (~1,240 pts, ~90 KB; served gzip/brotli).
  - `public/assets/profile.json` — 300-pt downsample: `{ d: [...], elev: [...], waypoints: [{id, d, elev}] }`.
  - Waypoint anchors (§2.1 coords) snapped to nearest route point → merged into `src/data/waypoints.ts` progress values (printed by the script; executor pastes).

### 7.3 `03_tiles.py` (terrain geometry)
- Grid: 8×8 km tiles aligned to local origin, over the corridor bbox. Ring bbox becomes **one** low-res mesh.
- LODs per tile: **L0** 30 m grid (only tiles intersecting a 6 km buffer of the route — est. 10–14 tiles); **L1** 90 m grid (all corridor tiles — est. ~24); **L2** ring mesh at 240 m.
- Each tile: regular grid → vertex positions in local frame → **edge skirts dropped 60 m** (hides LOD cracks) → planar UVs mapped to that tile's texture → export GLB (raw, uncompressed; `trimesh` or a hand-rolled GLB writer — it's a trivial binary format for a single mesh).
- Output: `work/tiles_raw/{lod}/{tx}_{ty}.glb` + `work/tilemap.json` (tile ids, local bboxes, which have L0).

### 7.4 `04_imagery.py`
- STAC search on `https://earth-search.aws.element84.com/v1`, collection `sentinel-2-l2a`, ring bbox, dates **2025-10-01 → 2025-12-15**, `eo:cloud_cover < 10`. Prefer a single-date full-coverage mosaic (Khumbu usually needs 2 scenes); record chosen scene IDs in `pipeline/scenes.lock.json` (committed — this is what makes reruns deterministic).
- Fetch B04/B03/B02 (10 m) via windowed COG reads for the bbox only (rasterio can read HTTP ranges — no full-scene downloads).
- True-color composite + **grade (fixed numeric recipe, tune once at M2):** per-channel percentile stretch (P2→P98), snow highlight rolloff (soft knee above 0.85), shadow lift +0.06, saturation ×1.12, blue-bias +0.03 in values below 0.3 (cold shadows), then **multiply hillshade** (from 7.1, resampled) at 65% opacity. Output is the *final* look — the app does no color work.
- Cut per-tile PNGs in local frame: L0 tiles 2048², L1 1024², ring 4096². Also emit 1024²/512² mobile variants.
- Outputs: `work/tex/{lod}/{tx}_{ty}_{res}.png`.

### 7.5 `05_encode.sh`
- Meshes: `gltfpack -i in.glb -o out.glb -cc -kn -vp 14 -vt 12` + simplification for L0: `-si 0.35` (target ≈ 35–45k tris/tile), L1 `-si 0.5` of the 90 m grid (≈ 6–9k), ring `-si 0.5` (≈ 25k). meshopt compression on (`-cc`).
- Textures: `basisu -ktx2 -etc1s -q 204 -mipmap` per PNG.
- Emits `public/assets/manifest.json` (§7.6) with byte sizes + sha1s.

### 7.6 `manifest.json` (the app's single source of asset truth)
```json
{ "origin": {"epsg": 32645, "e": 486xxx, "n": 308xxxx},
  "totals": {"dist": 62000, "ascent": 6015},
  "ring": {"mesh": "ring.glb", "tex": {"hi": "ring_4096.ktx2", "lo": "ring_1024.ktx2"}},
  "tiles": [{"id": "3_7", "bbox": [x0,z0,x1,z1], "center": [x,z],
              "l0": {"mesh": "...", "bytes": 412000}, "l1": {"mesh": "..."},
              "tex": {"hi": "3_7_2048.ktx2", "lo": "3_7_1024.ktx2"}}] }
```

### 7.7 `06_validate.py` (CI gate — build fails if violated)
- Route-vs-terrain max vertical error < 8 m over L0 tiles (sampled every 100 m along route).
- Total payload: HIGH tier ≤ **32 MB**, LOW tier ≤ **16 MB**; single tile mesh ≤ 600 KB; JS budget checked separately (§9.1).
- Every manifest entry exists on disk; no PNG leaks into `public/assets`.

### 7.8 Licensing & attribution (rendered in Outro, small mono text)
- `Terrain: Copernicus DEM © ESA / Airbus (2025)` · `Imagery: contains modified Copernicus Sentinel-2 data (2025)` · `Trail data © OpenStreetMap contributors (ODbL)`. All three permit commercial use with attribution. **EOX rendered tiles, Google tiles, Mapbox tiles: never** (licensing, D-06).

---

## 8. Runtime architecture

### 8.1 Boot sequence
1. `index.html` paints instantly: paper background, title stack (HTML, no JS), loader.
2. Feature check: no WebGL2 / `prefers-reduced-motion` + no-JS paths → §10.
3. `quality.ts` picks boot tier (§9.2) → chooses manifest variant urls.
4. Preload phase A (blocking intro-release): fonts, `route.json`, `profile.json`, ring mesh+tex, first 3 corridor tiles by route order. Loader shows real byte progress; the loader graphic **is the elevation profile SVG drawing itself in** (stroke-dashoffset = load %).
5. Phase B (background): remaining tiles in route order (progress-directed prefetch: always keep tiles for `p+0.15` resident).
6. `loadPhase: 'ready'` → intro cue fades in, Lenis unlocks (scroll is locked until ready; track height exists from first paint so there's no layout jump).

### 8.2 Scene graph
```
<Canvas gl={{antialias: tier!=='LOW', powerPreference:'high-performance'}} dpr={tierDPR} frameloop='always'>
  <Sky/>                       // gradient dome shader, zenith #35506B → horizon #C9D4DC, subtle dither
  <Terrain/>                   // ring + tiles, unlit, fog-injected
  <RouteLine/> <HikerMarker/>
  <CameraRig/>                 // Theatre-bound camera + target
</Canvas>
```
No lights, no shadow maps, no postprocessing passes (fog + grade are baked/injected). `three` color management default (sRGB output); textures flagged sRGB.

### 8.3 Terrain (`Terrain.tsx`)
- Loads via `GLTFLoader + MeshoptDecoder`, `KTX2Loader` (transcoder from `/decoders/`).
- Material: `MeshBasicMaterial({map})` + `onBeforeCompile` injecting **exponential height fog + aerial perspective** (`fog.glsl.ts`): `fogFactor = 1−exp(−density·dist·exp(−(worldY−camY)·falloff))`, mix to `--haze` rgb; second mix adds slight desaturation+blue by distance (aerial perspective). Params in `CONFIG.FOG = {density: 4.5e-5, falloff: 6.5e-4, hazeColor: 0xC9D4DC}`.
- LOD swap per tile per frame (cheap loop, ≤30 tiles): distance from camera to tile center < `CONFIG.LOD_NEAR` (10 km) and tier permits → L0 else L1. Hysteresis 1 km to prevent thrash. Meshes swapped by visibility toggle (both resident once loaded), `frustumCulled: true`.
- All tiles share geometry origin = local frame; no per-frame matrix math.

### 8.4 Route line & hiker (`RouteLine.tsx`, `HikerMarker.tsx`)
- `Line2/LineGeometry` from three examples (via drei `<Line>`), worldUnits=false, linewidth 2.5px, color `#E8562A`, `depthTest: true`, `polygonOffset` to win z-fights, positions lifted +12 m above terrain.
- Reveal: `geometry.instanceCount = floor(p_route × (N−1))` per frame (D-22).
- Hiker: single sprite (16px disc texture, signal orange, white 1px ring) at `route(d)`, +2s pulse; scale clamps 12–20px screen-space.

### 8.5 Camera (`CameraRig.tsx` + `theatre/project.ts`)
- Theatre project `EBC`, sheet `Flythrough`, sequence length 100. Objects: `cam` `{x,y,z,fov}`, `target` `{x,y,z}`. Values → refs via `onValuesChange`; `useFrame`: `camera.position.set(...); camera.lookAt(target); camera.fov + updateProjectionMatrix` when changed. Small smoothing `damp(current, goal, 6, dt)` irons keyframe micro-kinks.
- Dev: dynamic `import('@theatre/studio')` + `@theatre/r3f` extension → full viewport gizmo editing; `?editor` query flag enables it so authored prod builds stay clean.
- Prod: `getProject('EBC', {state: json})`; **`sequence.position = progress × 100`** each frame — never `play()`.
- State JSON export committed at `src/theatre/flythrough.state.json` (exported from studio UI).
- **[HUMAN] authoring session (M4):** Rajan keyframes S1–S12 against the shot list (§3). Constraints for whoever authors: min 150 m AGL (30 m DEM looks blocky closer), fov 55 base (drama moments 62–66), bank/roll = 0 always, target leads camera along route by 400–900 m.
- **8.5.1 Escape hatch** (only on M0 smoke-test failure): `CatmullRomCurve3` rails for cam+target from `camera_path.json` (same shape: `[{t, x,y,z}]`), authored via a 200-line dev panel (click-to-place keys, drag altitude, export JSON). Interface `CameraDriver { setProgress(p): {pos, target, fov} }` isolates either implementation — build against this interface from day one.

### 8.6 Scroll (`lib/scroll.ts`)
```ts
const lenis = new Lenis({ lerp: 0.09, smoothWheel: true, syncTouch: false });
lenis.on('scroll', ScrollTrigger.update);
gsap.ticker.add((t) => lenis.raf(t * 1000)); gsap.ticker.lagSmoothing(0);
const master = gsap.timeline({ scrollTrigger: {
  trigger: '.scroll-track', start: 'top top', end: 'bottom bottom',
  scrub: true, invalidateOnRefresh: true,
  onUpdate: (self) => store.setProgress(self.progress) }});
```
- Card tweens are placed on `master` at the §3 progress windows (duration in progress-space; `master` has duration 1).
- The canvas + overlay are `position: fixed`; `.scroll-track` is an empty 1600vh sizer. No pinning needed (nothing else scrolls).
- iOS check at M6: if rubber-banding artifacts, set `syncTouch: true` and retest; record in `DEVIATIONS.md`.

### 8.7 State (`state/store.ts`)
- zustand: `{ progress, routeProgress, tier, activeWaypoint, loadPhase }`. `progress` written from ScrollTrigger at ≤120 Hz — **transient**: scene/HUD/profile subscribe via `store.subscribe(sel, cb)` into refs/DOM writes; React re-renders only on `activeWaypoint`, `tier`, `loadPhase` changes.
- `routeProgress` = eased remap (§3); `route.ts` exposes `sample(d): {pos, elev, day, km}` via binary search + lerp over `route.json`.

### 8.8 UI layer (`ui/`)
- **Hud**: top-left stack, mono: `ALT 3,440 M · KM 19.2 · DAY 03`. DOM text updated at 10 Hz via subscription (no React state). Digit roll per §4.4. Top-right: wordmark `EBC/62` (mono) → links to outro.
- **WaypointCard**: one component, content-driven (`data/waypoints.ts`); desktop 380px, anchored alternating left/right (WP order L,R,L,R,L) with 32px inset; mobile: bottom sheet above profile, full-bleed minus 16px. Enter/exit per §4.4, driven by master-timeline tweens (not independent ScrollTriggers).
- **ElevationProfile** (full spec): fixed bottom, full-width, height 76px desktop / 56px mobile; paper strip (`--paper-warm`, hairline top); SVG: area fill ink@8%, elevation stroke ink 1.5px, waypoint ticks (2px×6px ink) + diamond at active, marker = signal dot r3 + vertical hairline to top; x = distance. Progress marker via `transform: translateX` on a group (no path recompute). Pointer: click/drag seeks — x → d → inverse pacing map → `lenis.scrollTo(y)`. Hover tooltip (desktop only): mono `4,830 M · KM 48`.
- **Intro/Outro/Loader**: per §3/§8.1. Outro is normal DOM after the track (scrollable past the canvas release at p=1: canvas fades to `--ink` under it).
- Overlay container: `position: fixed; inset: 0; pointer-events: none;` interactive children re-enable.

### 8.9 `config.ts` (excerpt, all tunables)
```ts
export const CONFIG = {
  SCROLL_VH: 1600, SEQ_LEN: 100, INTRO_P: 0.06, OUTRO_P: 0.94,
  ROUTE_EASING: [[0.06,0],[0.16,0.10],[0.28,0.31],[0.40,0.47],[0.55,0.63],[0.68,0.77],[0.82,0.87],[0.94,1]],
  LOD_NEAR: 10_000, LOD_HYSTERESIS: 1_000, PREFETCH_AHEAD: 0.15,
  FOG: { density: 4.5e-5, falloff: 6.5e-4, hazeColor: 0xC9D4DC },
  CAM: { minAGL: 150, baseFov: 55, damp: 6 },
  TIERS: { HIGH: { dpr: 2, tex: 'hi', l0: true }, MED: { dpr: 1.5, tex: 'hi', l0: true },
           LOW: { dpr: 1, tex: 'lo', l0: false } },
  HUD_HZ: 10,
} as const;
```
---

## 9. Performance engineering (the known hard part — treated as a feature)

### 9.1 Hard budgets (gates, not goals)

| Metric | HIGH (desktop) | LOW (mid-range mobile) |
|---|---|---|
| Sustained FPS | 60 | ≥ 30 (no dips < 24 during card enters) |
| Visible triangles | ≤ 300 k | ≤ 130 k |
| Draw calls | ≤ 60 | ≤ 40 |
| Total asset payload | ≤ 32 MB | ≤ 16 MB |
| JS (gz, initial) | ≤ 450 KB | same |
| GPU texture memory | ≤ 180 MB | ≤ 90 MB |
| Time to interactive intro (4G / mid-device) | — | ≤ 5 s (phase-A only) |

### 9.2 Tier selection (`lib/quality.ts`)
- Boot heuristic: `LOW` if (`navigator.deviceMemory ≤ 4`) or (mobile UA and `hardwareConcurrency ≤ 6`); `MED` if mobile else `HIGH`.
- drei `<PerformanceMonitor>`: `onDecline` → step tier down (never up-step more than once, 10 s cooldown; DPR changes first, then L0→L1, then texture tier on next tile loads). Persist chosen tier in `sessionStorage`.
- Debug: `?tier=low|med|high` override + `?stats` mounts stats-gl.

### 9.3 Known perf tactics already locked into the design
Baked lighting (D-10, no lights/shadows) · unlit materials · meshopt+KTX2 (GPU-resident, fast decode) · fixed tile count with hysteresis LOD · zero per-frame React renders (§8.7) · no postprocessing · single fixed canvas (no resize thrash) · decoders local + warmed during phase A · `powerPreference: high-performance` · textures `anisotropy: 4` HIGH / 1 LOW.

### 9.4 Measurement protocol (every milestone from M3 on)
1. Dev overlay: stats-gl (fps, gpu ms, draw calls) — record numbers in the milestone PR description.
2. Chrome DevTools, 4× CPU throttle, 1.6 Mbps: full scroll-through capture; zero long tasks > 120 ms after phase A.
3. Real device pass at M6 gate: Pixel 6a-class Android + a 2-gen-old iPhone via BrowserStack (or Rajan's devices); scroll fast, scroll slow, rotate, background/foreground.
4. `06_validate.py` payload check in CI on every push.

## 10. Accessibility, fallbacks, SEO

- **`prefers-reduced-motion`**: Lenis disabled (native scroll), scrub replaced by chapter snapping — prev/next buttons + waypoint index jump straight to each waypoint's camera pose (sequence.position set directly, 0.4s opacity dip instead of motion). Cards render statically.
- **Keyboard**: ↑/↓ = viewport scroll, Home/End, 1–5 = jump to waypoint. Focus outlines: 2px `--signal` offset 2px (square).
- **Screen readers**: overlay content is real DOM in document order (intro → waypoints → outro); canvas `aria-hidden`; waypoint activation announces via `aria-live="polite"` region fed by `activeWaypoint`.
- **No WebGL2 / fetch failure**: `<Fallback/>` — poster jpg (authored at M7 from the Tengboche panorama frame) + full itinerary as text + CTA. The page is never blank.
- **SEO/OG**: static `index.html` already contains title/description/OG tags + og-image (1200×630 crop of poster); content text is server-present (it's static HTML), so the page indexes without JS.
- Mobile: profile takes 56px; cards as bottom sheets; hero title sizes via clamp; touch scroll native-feel (Lenis `syncTouch:false` unless M6 says otherwise).

## 11. Deployment & ops

- **Cloudflare Pages**, project `ebc-flythrough`, production branch `main`. Build: `npm ci && npm run build` (runs `06_validate.py` first via npm script; pipeline outputs are committed, so CI never runs the heavy pipeline).
- `public/_headers`: `/assets/*` and `/decoders/*` → `Cache-Control: public, max-age=31536000, immutable`; `/` → `max-age=0, must-revalidate`.
- Domain: **[HUMAN]** — buy at M7 (suggestions: see brief's open question; the app ships fine on `*.pages.dev` meanwhile).
- Analytics: Cloudflare Web Analytics snippet (cookieless, no banner). Track scroll-depth milestone events (25/50/75/100 via `progress` thresholds) with `navigator.sendBeacon` to CF analytics custom events — v1 optional, ≤ 20 lines.
- `robots.txt` allow all; `sitemap` unnecessary (single URL).

## 12. Milestones (each ≈ one executor session; do not reorder)

**M0 — Scaffold & smoke test (½ day)**
Vite+TS+React 18 scaffold per §6; pinned deps install clean; blank R3F canvas renders a box; Theatre 0.7.2 studio opens in dev with an editable object; gsap+lenis tick; GitHub repo created, Cloudflare Pages wired to `main` (§15.4), `STATUS.md` + `DEVIATIONS.md` created. *AC: `npm run dev` shows box; studio gizmo drags; `npm run build` succeeds; bundle < 450 KB gz; versions logged in DEVIATIONS.md; `ebc-flythrough.pages.dev` serves the build. If Theatre smoke test fails → invoke §8.5.1 decision with Rajan before proceeding.*

**M1 — Pipeline part 1: DEM + route (1 day)**
`01_fetch_dem.py`, `02_route.py` complete; [HUMAN] supplies `route_source.geojson`. *AC: `dem_utm.tif` opens in QGIS with plausible Khumbu relief; `route.json` totals: dist 58–66 km, ascent 5–7 km; `06_validate.py` route checks pass; profile.json plots correctly in a throwaway notebook.*

**M2 — Pipeline part 2: tiles + imagery + encode (1–2 days)**
`03_tiles.py`, `04_imagery.py`, `05_encode.sh`; grade recipe tuned once against 2–3 reference screenshots. *AC: full asset set in `public/assets/` within §9.1 payload budgets; a viewer scratch page renders all tiles + ring correctly positioned with textures; no visible tile seams from ≥ 150 m AGL; skirts invisible; scene IDs locked in `scenes.lock.json`.*

**M3 — Scroll + camera harness + terrain in app (1 day)**
Scroll system §8.6, store §8.7, Terrain §8.3, RouteLine §8.4, CameraRig with a *placeholder* linear camera path along the route at 400 m AGL. *AC: full scroll-through works with LOD swaps; route reveals; fog reads as aerial haze; desktop 60 fps, DevTools-throttled ≥ 30; zero React renders during scroll (React DevTools profiler screenshot).*

**M4 — Camera authoring [HUMAN with prepared harness] (1–2 sessions)**
Executor prepares: `?editor` mode, shot-list overlay hints (S1–S12 progress markers on the profile), AGL warning readout (camera height minus terrain sample, turns `--signal` below 150 m). Rajan keyframes the 12 shots; exports state JSON; commits. *AC: state JSON in repo; scroll-through matches §3 beat table ±0.02p; no keyframe pops (velocity continuity eyeballed); AGL ≥ 150 m everywhere.*

**M5 — UI layer (1–2 days)**
Intro, Hud, WaypointCards (5), ElevationProfile with seek, Outro, Loader; fonts subset + preloaded; copy from §3.1. *AC: pixel-review against §4 (checklist: hairlines 1px, zero radii, zero soft shadows, signal orange only on route/markers/CTA, type scale exact); cards enter/exit at spec windows; profile marker synced within 1 px; seek works; mobile layout correct at 390×844 and 360×800.*

**M6 — Performance & device pass (1 day)**
Tier system live; PerformanceMonitor wired; prefetch-ahead working; real-device protocol §9.4 executed and numbers recorded. *AC: all §9.1 budgets green on Pixel-6a-class; iOS scroll feel signed off (syncTouch decision recorded); no long tasks > 120 ms post-load.*

**M7 — Fallbacks, a11y, meta, deploy (1 day)**
§10 complete; poster + OG authored; CF Pages live with headers; analytics snippet. *AC: Lighthouse: a11y ≥ 95, SEO ≥ 95; reduced-motion path usable end-to-end; keyboard path usable; `*.pages.dev` URL live; bundle analysis shows no `@theatre/studio` in prod chunks.*

**M8 — Polish week [HUMAN taste passes, small tickets]**
Grade tweaks, pacing curve tweaks, copy polish, waypoint micro-timing, share/OG QA, LinkedIn launch post assets (3 screen recordings ≤ 30 s). *Exit: URL is the portfolio. Update brief's open questions (domain).*

## 13. Pre-mortem (top risks, mitigations already embedded)

1. **30 m DEM looks blocky in close-ups** → min 150 m AGL rule (§8.5), fog softening, baked hillshade adds micro-read. Residual risk at Namche bowl (steep + close): if ugly at M4, raise that shot to 250 m AGL — do not add a detail-displacement shader (scope trap).
2. **Sentinel-2 snow blows out / cloud gaps** → date-window + cloud filter + graded knee (§7.4); fallback: switch `scenes.lock.json` to Nov 2024 scenes — a re-run, not a redesign.
3. **Theatre 0.7 breaks on install/build** → M0 smoke test catches it day one; §8.5.1 escape hatch is pre-designed behind `CameraDriver`.
4. **Scroll-jack fatigue** (users hate fighting scroll) → Lenis lerp is mild (0.09), native touch scrolling kept, chapter keys + profile seek give control; outro reachable in ~8 flicks. Test with 3 real humans at M8.
5. **Asset budget creep** → `06_validate.py` is a CI gate, not advice.
6. **Mobile thermal throttling on long dwell** → tier down-step on `onDecline` handles it; static camera holds (intro/outro) drop to 30 fps cap via `frameloop='demand'` + invalidate-on-scroll — implement only if M6 numbers demand it.
7. **The demo reads "tech demo" instead of "product"** → the outro CTA + wordmark + embeddable framing ("this could be your route") is the pitch; M8 includes a 30-second "what buyers see" review with fresh eyes.

## 14. Open items for Rajan (everything else is decided)

1. `route_source.geojson` export (M1, ~30 min, instructions in pipeline/README).
2. Camera keyframing sessions (M4) — the one genuinely creative-taste task.
3. Domain purchase + name (M7; doesn't block anything).
4. Copy sign-off (§3.1) and grade sign-off (M2 screenshots).

*Attribution reminder (ships in Outro, §7.8): Copernicus DEM © ESA/Airbus · contains modified Copernicus Sentinel-2 data · © OpenStreetMap contributors.*

---

## 15. Execution operations (process layer — added after completeness review)

### 15.1 Explicit "no" decisions (implicit before; locked now)

| # | Decision | Choice | Rationale |
|---|----------|--------|-----------|
| D-29 | Backend / database / auth | **NONE. Pure static site.** No Firebase, no Supabase, no serverless functions | Nothing in v1 scope needs one. Contact CTA = `mailto:` link. First thing that ever needs a backend (lead forms, client CMS) arrives with the first paid client — decide then, not now |
| D-30 | Docker | **No** | App is a static Vite build; pipeline is a Python venv (`requirements.txt` pinned) + Node 20. Both run natively on macOS/Linux. If the pipeline env ever breaks across machines, that's a 20-line Dockerfile later — not speculative infrastructure now |
| D-31 | Test framework | **No unit-test suite in v1.** Quality gates = TypeScript strict + `06_validate.py` in CI + milestone AC protocol (§9.4). One optional Playwright smoke test at M7 (page loads, scrolls to end, zero console errors) | A demo with one page and no business logic; manual protocol + CI data gate covers the real risks |
| D-32 | Error monitoring | **None** (no Sentry). Cloudflare Web Analytics only; optional 10-line `window.onerror` beacon at M8 | Static site, no user data, low failure surface |
| D-33 | Secrets | Exactly one: OpenTopography API key (DEM fallback path), in `pipeline/.env`, gitignored. The app and CI need **zero** secrets besides the CF Pages deploy token GitHub provides | Attack surface ≈ 0 |
| D-34 | CMS / i18n | No, English only | Non-goals list; buyers are EN-market |

### 15.2 Git & repo operations

- **Host:** GitHub, repo `ebc-flythrough`. Private until M7; **public at launch** — the repo itself is portfolio evidence.
- **Branching:** trunk-based. `main` is always deployable. One branch per milestone (`m3-scroll-camera`), squash-merged via PR. **The PR description is a memory artifact:** it must contain the AC checklist (checked) and measured perf numbers.
- **Commits:** `M<n>: <imperative summary>` (e.g., `M3: wire ScrollTrigger master timeline to store`).
- **Binary assets:** committed to **plain git — no LFS** (D-35). Total ~30 MB, largest file < 5 MB; well under GitHub limits. LFS would add checkout friction (CF Pages, fresh executor clones) for zero benefit at this size. Pipeline re-runs overwrite in place; if repo history ever exceeds ~300 MB, move assets to Cloudflare R2 + a fetch script — do not retrofit LFS.
- **Tags:** `v1.0` at public launch; tag before any risky refactor.

### 15.3 Cross-session / cross-model memory protocol (D-36)

Executor sessions (Opus, Sonnet, Codex — interchangeable by design) share **no chat history**. The repo is the only memory. Three files carry it:

1. **`ARCHITECTURE.md`** — immutable spec. Executors never edit it; change requests go to Rajan.
2. **`STATUS.md`** — living state, updated at the end of *every* session. Fixed schema:

```md
# STATUS
Current milestone: M4 (in progress)
Last session: 2026-08-12 · model: sonnet · completed M3, all ACs green
Perf snapshot: 60fps desktop / 34fps 4×-throttle / bundle 312KB gz / payload 27.4MB
Next action: build ?editor harness (shot-list overlay + AGL readout), then hand to Rajan
Blocked on: —
AC ledger: M0 ✅ · M1 ✅ · M2 ✅ · M3 ✅ · M4 ⬜ · M5 ⬜ · M6 ⬜ · M7 ⬜ · M8 ⬜
```

3. **`DEVIATIONS.md`** — append-only log: date · spec section · what changed · why. Never delete entries.

**Session ritual (paste this into every executor session prompt):**
> Read `ARCHITECTURE.md` §0 and the section for the current milestone in `STATUS.md`, plus `DEVIATIONS.md`. Do only that milestone. Before ending: verify its ACs, update `STATUS.md` (schema above), commit, push, open the milestone PR with AC checklist + perf numbers.

`src/config.ts` is the fourth memory surface: every tuned number lives there, so tuning survives model switches. A session that ends without updating `STATUS.md` is a failed session regardless of code written.

### 15.4 Environments & deploy cadence (amends "deploy at M7")

- **Deploy from M0, launch at M7.** Cloudflare Pages is wired to the repo on day one: every push to `main` → production at `ebc-flythrough.pages.dev` (unlisted is fine); every milestone PR → automatic preview URL.
- Why: M3–M6 require testing on real phones, which requires a URL. Deploying must be a non-event by the time it matters.
- **M7 becomes:** custom domain + meta/OG + public announcement — not "first deploy."
- **Rollback:** CF Pages one-click rollback to any previous deployment, or `git revert` + push. No other process.

### 15.5 Hosting decision record (asked and answered, closing D-15)

Vercel: excellent DX but 100 GB/mo free bandwidth — a 27 MB payload × a good LinkedIn/Awwwards day burns it, then the portfolio piece goes dark or costs money. Netlify: same shape of cap. GitHub Pages: no custom headers (breaks immutable caching), no preview deploys. **Cloudflare Pages: unmetered static bandwidth, `_headers` support, per-PR previews, instant rollback, and R2/Workers adjacent if a later variant ever needs them. Chosen; revisit only if SSR ever enters scope (it won't for v1).** Firebase Hosting: metered (10 GB/mo free) + pulls toward an ecosystem we explicitly don't need (D-29).

---

## 16. Claude Code execution profile (model segregation)

Execution happens in **Claude Code**, one session per milestone, `/clear` between milestones. Model is chosen per milestone with `/model` (or `claude --model <alias>` at launch). Use aliases (`opus`, `sonnet`), not version strings.

### 16.1 Model assignment per milestone (D-37)

| Milestone | Model | Why this tier |
|---|---|---|
| M0 scaffold + smoke test | **sonnet** | Mechanical, fully specified; pass/fail smoke test needs no deep judgment |
| M1 pipeline: DEM + route | **sonnet** | Scripted geospatial work against an exact spec; `06_validate.py` catches errors objectively |
| M2 pipeline: tiles + imagery + encode | **opus** | Highest-novelty engineering in the project (GLB writer, UVs, skirts, grade recipe) — ambiguity is where cheaper models bleed |
| M3 scroll + camera harness + terrain runtime | **opus** | Core runtime integration; perf-sensitive architectural glue; mistakes here are expensive to unwind |
| M4 editor harness prep | **sonnet** | Dev tooling to spec; the creative work is Rajan's keyframing, not the model's |
| M5 UI layer | **opus** | Design-fidelity work; §4 compliance and motion feel are judgment-heavy |
| M6 performance & device pass | **opus** | Diagnosis under uncertainty (profiling, thermal, tier tuning) — classic Opus territory |
| M7 fallbacks, a11y, deploy | **sonnet** | Checklist execution against explicit ACs |
| M8 polish tickets | **sonnet** | Small scoped tickets; escalate individual tickets to opus only if taste-critical |

**Escalation rule:** if a sonnet milestone fails its ACs twice, stop, revert the branch to its start, rerun the milestone fresh on opus (fresh > patching a confused attempt). Log the escalation in `DEVIATIONS.md`. **Never** use haiku for code on this project. **De-escalation is banned** — don't run an opus-assigned milestone on sonnet to save tokens.

Plan mode: start every milestone session in plan mode (shift+tab), let the model present its milestone plan against the ACs, approve, then execute.

### 16.2 `CLAUDE.md` (create verbatim at M0 — Claude Code auto-loads this every session)

```md
# EBC Flythrough — session rules

You are executing ONE milestone of a fully-specified build. ARCHITECTURE.md is the
spec and it is immutable — never edit it, never deviate without logging in DEVIATIONS.md.

## Every session, in order
1. Read STATUS.md → identify current milestone.
2. Read ARCHITECTURE.md §0 (rules) + §12 entry for this milestone + DEVIATIONS.md.
3. Do ONLY this milestone, on branch m<n>-<slug>.
4. Verify every AC. Then update STATUS.md (keep its schema), commit, push,
   open PR titled "M<n>: <name>" with AC checklist + measured perf numbers.
A session that ends without a STATUS.md update is a failed session.

## Hard rules (from ARCHITECTURE.md §0 — full text there)
- Pinned deps only (§5). No new deps, no major upgrades, no Tailwind, no React 19.
- No backend, no Docker, no test framework beyond pipeline/06_validate.py (§15.1).
- All tunables in src/config.ts. Design tokens per §4 — zero radius, no soft
  shadows, signal orange #E8562A only on route/markers/CTA.
- [HUMAN] items: prepare the harness, then STOP and hand off to Rajan.
- Budget gates (§9.1) are hard. Run pipeline/06_validate.py before any deploy.

## Commands
- dev: npm run dev · build: npm run build (runs validate first)
- pipeline: see pipeline/README.md (python venv; run order 01→06)

## Model policy (§16.1)
This milestone's assigned model is listed in ARCHITECTURE.md §16.1. If you are not
that model tier, say so and stop.
```

### 16.3 Kickoff prompt (M0) — also usable as the template for every later milestone

The first prompt bootstraps the repo (ARCHITECTURE.md is the only file that exists yet). Later milestones use the short form: *"Read CLAUDE.md and follow it. Current milestone per STATUS.md. Plan first."*

```text
/model sonnet

You are executing M0 of a fully-specified project. The only file in this folder is
ARCHITECTURE.md — it is the complete spec and it is immutable.

Do this, in order:
1. Read ARCHITECTURE.md in full. Pay particular attention to §0 (rules of
   engagement), §5 (pinned versions), §6 (repo structure), §12 M0 (your milestone
   + acceptance criteria), §15 (git/ops rules) and §16 (model policy — you are
   sonnet, which is correct for M0).
2. Enter plan mode first: present your M0 plan mapped line-by-line to the M0
   acceptance criteria, including the Theatre.js smoke-test steps. Wait for my
   approval before writing anything.
3. On approval: create CLAUDE.md exactly per §16.2, STATUS.md per the §15.3 schema
   (AC ledger all ⬜, current milestone M0), and an empty DEVIATIONS.md. Then
   scaffold per §6 with the §5 pins verbatim, verify each pinned version exists
   with `npm view` (nearest-patch substitutions logged in DEVIATIONS.md), and run
   the M0 smoke tests: R3F canvas renders a box; @theatre/studio 0.7.2 opens in
   dev and an editable object's gizmo drags; gsap + lenis tick; `npm run build`
   passes with bundle < 450 KB gz.
4. Git: `git init`, initial commit of ARCHITECTURE.md alone, then M0 work on
   branch m0-scaffold with commits per §15.2. Create the private GitHub repo
   `ebc-flythrough` with `gh` if authenticated; otherwise print the exact
   commands for me to run.
5. Cloudflare Pages needs my browser login: prepare everything (build output dir,
   `public/_headers` per §11), then give me a numbered click-path to wire the repo
   to CF Pages, and stop there.
6. If the Theatre smoke test fails: do NOT work around it. Report the exact error
   and stop — §8.5.1 is a decision I make, not you.
7. End of session: update STATUS.md (schema §15.3), open PR "M0: scaffold" with
   the AC checklist and measured bundle size. A session that ends without a
   STATUS.md update is a failed session.
```

After M0, every session starts with the short form — `/model <per §16.1>` then: *"Read CLAUDE.md and follow it. Current milestone per STATUS.md. Plan mode first."*
