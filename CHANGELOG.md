## V2.11.2-UI — Advanced appearance (2026-12-03)

- CM-only shared controls for main panel transparency (0–100%, default 22%), background placement (centre/top/bottom/custom X/Y), background blur (0–20 px) and optional podium rank-change animation.
- Immediate local slider preview; shared save uses existing owner-only RLS. Background opacity remains independent. Existing media is reused during slider changes; image and video supported. No background means main panels retain their normal solid style. Elite Arena media header uses the same transparency as other main panels.
- Podium animates changed slots only on a subsequent update in the same season/mode; no initial animation or score-only animation. Honors reduced-motion preference. Existing sorting/tie logic unchanged.
- Requires UI2 SQL migration before deploying for shared persistence; existing theme, layout, background URL and opacity remain unchanged. Migration adds bounded columns and restricted authenticated column grants. No match/season/player changes.
- Certificate Studio source and references unchanged. Live Supabase and native Safari verification pending. Security audit remains paused at B7.4; this is a visual upgrade, not the planned performance or concurrency release.

## V2.11.1-UI.1 — Layout compatibility (2026-12-02)

- Expanded clan_settings_layout_check to allow command-center and elite-arena, retaining the original five identifiers. CM confirmed saving works.

## V2.11.1-UI — Layout polish (2026-12-02)

- Added Command Center: desktop split leaderboard, ordered podium list, two-column administrative workspace and responsive stacked mobile layout.
- Added Elite Arena: cinematic hero, competition stage podium, integrated statistics and spacious modular admin workspace.
- Polished all five existing layouts: consistent controls, dropdown chevrons, focus states, spacing, table typography and collapsible management/approval sections.
- All seven layouts use existing CM-only shared appearance save and preview; existing color themes and background media remain independent. Unknown layout values fall back to Classic.
- Kept certificate renderer and artwork references byte-for-byte unchanged. No SQL changes; live save depends on existing database layout-value constraints and must be checked after deployment.
- Security audit paused at B7.3; B7.4 is next. This UI release does not complete the separate planned concurrency upgrade.

## V2.11.0 — B6 deployment and B7.1–B7.3 audit checkpoint (2026-12-02)

- CM reported all 24 live frontend regression checks passed. Late-entry database trigger enabled and verified; all nine match-result triggers enabled.
- Anonymous table-grant audit matched expectations; manager read isolation simulation and three CM-only approval authorisation checks passed.
- B7.2-G: added CM-only season date column permissions via existing RLS, and season date validation trigger. Verified both seasons and all 38 match records preserved.
- B7.3: 13 check constraints validated, approval score trigger enabled, no invalid existing scores. Isolated adversarial write and concurrency tests remain outstanding.

## V2.11.0-B6 — Frontend release candidate (2026-12-02)

- Added SAST late-entry routing, manager reasons and CM review inbox; normal results retain existing 36-hour correction workflow.
- Added season date creation/editing, BR 50 / MP 100 input limits, 600 changed-record limit and partial-failure reporting.
- Existing certificate code and artwork references unchanged. Keep deployed artwork directory.
- Mixed submissions use separate RPCs and are not atomic. Season date edit checks existing results client-side; concurrent database protection remains outstanding. Client clock is advisory; server enforcement must be activated after live tests.
- B5 trigger installation verified by CM; B6 does not modify SQL. Isolated JavaScript checks only; live role, RLS and browser regression tests pending.

## V2.10.6 — Final collection

- Added final 13 themes and 39 upscaled JPEG assets. 38 base themes, 48 designs, 144 artwork references.
- World Class, Ultimate Frontier, Reawakening and Veiled Uprising use cropped concept-sheet sources; lower native detail. Other sources are individual artwork.
- Existing assets retained; no SQL changes. Live export testing pending.

## V2.10.5 — Cinematic collection expansion

- Added ten text-free cinematic backgrounds: Classic Ops, Steel Legion, The Forge, The Conquest, Anniversary, Winter War, New Order, Day of Reckoning, The Heat and Elite of the Elite.
- Added 30 upscaled JPEG assets (3600×2400, 5400×3600, 7200×4800). Four wide originals resized to certificate aspect ratio.
- 25 base cinematic themes, 35 selectable cinematic designs, 105 remastered asset references. Existing assets retained. No SQL changes.
- Live browser export testing pending.

## V2.10.4 — Complete existing cinematic artwork remaster
- All 25 existing cinematic designs (15 base themes including Tokyo Escape, plus 10 additional Going Dark variants) support Original, UHD 3600 × 2400, Premium 5400 × 3600 and Maximum 7200 × 4800 artwork. Tokyo assets unchanged.
- Matched original PNGs against embedded previews; Lanczos upscale and restrained unsharp mask, high-quality JPEG. Not native higher-resolution detail. No redesign or theme reordering.
- High-resolution artwork loads only during export. Remaining 23 procedural themes retain native vector rendering; no new artwork added.
- Export uses canvas.toBlob where available to reduce memory overhead, and rejects stale exports when settings change. Existing presets and database behavior retained. No SQL changes.
- Deploy index.html and artwork folder together.

## V2.10.3 — Tokyo Escape remaster pilot
- Original Tokyo Escape composition preserved; approved 3600, 5400 and 7200 pixel-wide upscaled JPEG assets loaded on export only.
- Independent artwork quality selector defaults to UHD; other themes retain original artwork pending remaster.
- Existing preview, export sizes and layout presets retained. No SQL changes.
- Upload artwork folder alongside index.html. Browser testing pending.

# V2.10.2 — Ultra HD export

- Added five native PNG export resolutions, default 3600 × 2400.
- Shared renderer scales all artwork and text coordinates; preview remains 1800 × 1200.
- Retained download, image-save and share fallbacks; added memory warning and lower-resolution retry guidance.
- No SQL changes. JavaScript syntax checked; live Safari and large-canvas export testing pending.

# V2.10.1 — Header customisation

- Added clan header size slider (50–300%) and independent reset.
- Added automatic theme colour toggle or fixed custom header colour.
- Header size and colour settings included in copy design and saved layouts; older presets default to original size.
- Existing PNG export and artwork retained. No SQL changes. JavaScript syntax checked; live browser testing pending.

# V2.10.0 — Certificate presets

- Copy selected design settings to other loaded awards; preserves rank artwork, player-specific wording and statistics.
- Named browser-local layout presets: save, overwrite, load, rename, delete. Theme and uploaded images excluded from presets; operator layers remain individual.
- No SQL changes. Live browser testing pending.

# V2.9.2 — Player name positioning

- Added independent horizontal and vertical player-name offsets and reset per certificate.
- Shared canvas renderer applies offsets to preview and PNG export.
- Retained V2.9.1 export handler and all artwork.
- JavaScript syntax checked; live browser testing pending. No SQL changes.

# V2.9.1 — PNG Export Hotfix

- Replaced detached data-URL download link with an attached, persistent PNG Blob link, triggered within the original button click.
- Added per-certificate export status and error messages, manual retry link, full-size image saving fallback, and native file sharing where supported.
- Invalidates stale exports on certificate redraw and releases temporary URLs when awards are removed.
- Retains original 1800 × 1200 canvas, artwork, text positioning, and insignia visibility. No SQL changes.
- JavaScript syntax and isolated Chromium tests passed: primary PNG download, fallback link, image preview, and stale export invalidation with sample archived season data. Live GitHub/Supabase and iPad Safari testing pending.

# V2.9.0 — Certificate text placement

- Added editable Fan Edition notice and automatic/on/off visibility.
- Added independent horizontal and vertical offsets and individual resets for leadership signature, slogan and Fan Edition notice.
- Shared canvas renderer applies settings to preview and PNG export.
- Preserved existing artwork, insignia controls and leaderboard code.
- No new cinematic artwork integrated: 15/38 themes remain illustrated.
- No SQL migration. JavaScript syntax checked; live browser testing pending. Settings remain temporary.

# V2.8.0 — Insignia visibility update (partial Volume III)

- Added independent Show rank insignia checkbox, enabled by default.
- Hides crown and stars in shared preview/export renderer; preserves selection and placement.
- Updated footer version.
- Retained 15 illustrated themes and Going Dark variants. No new artwork integrated; Volume III artwork remains pending.
- No database migration. Browser testing pending.

## V2.7.0 — Cinematic Collection Volume II

- Added nine distinct cinematic themes and ten additional Going Dark variants (11 total).
- Preserved six previous illustrated themes and existing editor controls.
- Updated Honkai theme name and footer version.
- Tropical Vision artwork unavailable in current filesystem; remains legacy design.
- Browser visual testing pending.

# V2.6.0 — Cinematic Collection Volume I

- Added illustrated New Vision City, Heavy Metal, Final Snow, The Hunt and Wild Dogs templates.
- Preserved Tokyo Escape and existing certificate controls.
- Updated footer version. No SQL changes.
- Going Dark and collaboration artwork deferred. Live browser testing pending.

# V2.5.4 — Operator layer & background removal (2026-12-01)

- Added separate operator layer with position, scale and opacity.
- Added experimental browser AI background removal via IMG.LY 1.7.0 CDN.
- Added manual eraser, undo, original image restore and remove operator.
- Preserved existing certificate controls and data.
- No SQL migration. AI CDN/model loading and live iPad testing pending. No automatic scenery reconstruction or menu-only inpainting.

# V2.5.3 — Insignia placement

- Added independent X/Y offsets and 25–250% scale per certificate.
- Added separate position and size resets; live canvas and PNG share placement.
- Retained crown artwork, rank defaults, and Tokyo Escape.
- No database changes. Browser testing pending.

## V2.5.2 — Selectable rank artwork
- Added eight selectable crown designs from the approved mockup board.
- Defaults: B gold, C silver with two-star overlay, G bronze.
- Artwork extracted from mockup; edge transparency and star overlay require visual verification.
- No database changes.

# V2.5.1 — Certificate studio refinements

- Clan-only default certificate header.
- Metallic drawn crown and silver/bronze medals replace emoji.
- Independent text colour controls and reset.
- Collapsible optional background settings.
- Correct footer version.
- Tokyo Escape artwork retained; other 37 themes remain legacy designs.
- No database changes. Browser testing pending.

# V2.5.0 preview
- Embedded original cinematic Tokyo Escape artwork.
- Restored crown, silver and bronze emoji rank symbols across themes.
- Retained editable text and image controls.
- Remaining 37 illustrated templates pending; existing designs retained.
- No SQL changes. Browser testing pending.

# V2.4.0 — Signature Certificate Collection

- Added theme-specific vector ornaments, including sakura branches, pagoda-inspired architecture and decorative weapon silhouettes for Tokyo Escape.
- Replaced starburst with numbered shield badges.
- Added statistics panel opacity (default zero).
- Added per-certificate text overrides and reset; actual numerical statistics remain unchanged.
- Retained 38 themes and background controls.
- Live browser testing pending; vector motifs are reused across some themes.

# V2.3.0 — 2026-12-01
- Added Honkai: Star Rail and Street Fighter fan editions; 38 themes total.
- Redesigned canvas with ten procedural motif families, two composition types, rank insignia and stat panels.
- Added image zoom and positioning; retained local upload and opacity.
- No SQL changes. Browser visual testing pending; designs share layout families, not 38 bespoke artworks.

# Ʀsƛ Crēw — Changelog
## V2.2.0 — 2026-12-01
- Added 36 CODM-inspired certificate themes with six decorative motif families and individual palettes.
- Per-certificate local PNG/JPEG/WebP background upload, opacity and removal; live canvas preview.
- Numeric season names now display with Season prefix.
- Existing award selection, rank accents and PNG download retained. No SQL changes. Customisation is temporary, not persisted. Browser testing pending.
## V2.1.0 — 2026-12-01
- Added CM-only season awards panel, archived seasons only, separate BR/MP top three, PNG preview and download.
- Ranking by kills then username, matching podium ordering; excludes players without matches.
- Updated footer version. No SQL changes. Certificates are generated from current archived data, not immutable award records. Live testing pending.
## V2.0.2 — 2026-11-28
- Replaced header slogan with RSA Crēw, Asidlali lah.
- HTML text-only change; no database or permission changes.
- Live visual verification pending.
## V2.0.1 — 2026-11-28
- Fixed mode switching: removed obsolete games counter reference from clearStandings.
- Allows standings, podium and roster to reset and reload when switching BR/MP.
- HTML only; no database or permission changes. Syntax checked; BR/MP switching confirmed working by owner.
## V2.0
- Owner-only activity log, administrator identity, before/after values, timestamps and filters.
- SQL patch for player UID write permissions. Player addition and audit log confirmed by owner.
## V1.9
- Optional CODM UID, editing and validation; appearance section renamed. Shared appearance permission patch.
## V1.8
- Five layouts, URL-based image/video backgrounds, opacity and preview; removed Entries counter.
## V1.7
- Collapsible standings and admin sections; admin panel opens after login.
## V1.6
- Independent BR/MP rosters, archive/restore/delete workflows, approvals, six themes, relocated login, removed affiliation disclaimer.
## V1.5
- Owner/manager roles, 36-hour correction rule, approvals, expandable player history.
## V1.4
- Daily M1/M2/M3 tracker, historical corrections and player management.
## V1.3
- Match numbering, Johannesburg match dates and unique daily match identification.
## V1.2 / V1.1
- Original release notes unavailable; features unverified.
## V1.0
- Initial leaderboard, podium, player statistics, admin login, Supabase and GitHub Pages (historical summary).
