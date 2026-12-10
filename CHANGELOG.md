# Ʀsƛ Crēw — Changelog

**Current stable production release:** V2.11.5-WB (CM-confirmed loading, archive controls and certificates work)  
**Last updated:** 2026-12-10 (SAST)  
**Prepared release candidate:** V2.11.8-SORT (based on V2.11.7-PS Lite; live device performance verification pending)  
**Security audit checkpoint:** B7.3 configuration review complete; resume at B7.4.

## V2.11.8-SORT — Sortable public standings (2026-12-10) — RELEASE CANDIDATE
- All six public standings columns (Rank, Player, Kills, Games, Avg., Best) are clickable, keyboard-accessible sort controls with direction arrows and aria-sort state. Click again to reverse direction. Names/rank start ascending when selected; score metrics start descending. Default official rank order is preserved on initial page load.
- Sorting changes the display order only. Official ranks, ties, top-three highlighting, podium, season awards and totals are unchanged. Average sorts by displayed one-decimal value, with unplayed players last in both directions. Equal values retain official order. Selection persists during refresh and view/mode changes within the open page; reload resets to official order. Expanded player details close on sorting and remain available on demand.
- Applies to both weekly and seasonal standings using existing in-memory data. No additional API requests, SQL, libraries, certificate module changes or background changes. No row filtering/search added. Initial HTML: 77,699 bytes (+3,332 bytes from PS Lite); default display requires no extra sorting pass and official rank assignment is linear.
- Tests: Node syntax validation and isolated Chromium with simulated Supabase passed all six columns in both directions, season ties, missing average handling, official rank/podium preservation, player insight expansion, no extra query calls on sort or weekly switch, weekly/mode separation, sort retention on manual refresh, 21 layout/viewport checks at 375/768/1440 px, and no uncaught JS errors. Native Safari/Android, live Supabase and device performance are not independently verified. No production writes.
- Deploy only index.html and CHANGELOG.md; keep certificate-studio-v2115.js, artwork and backgrounds unchanged. V2.11.5-WB remains the last explicitly confirmed stable baseline; test PS Lite and sorting on physical devices before sign-off. Security audit remains paused at B7.4.

## V2.11.7-PS Lite — On-demand recent games (2026-12-09) — RELEASE CANDIDATE
- Built directly from V2.11.5-WB, the restored working baseline, rather than the reverted player-insights implementation. User confirmed the rollback resolved phone slowness; exact cause of the previous regression remains unverified.
- One delegated click listener on the standings table replaces per-row handlers; a small accessible player-name button supports keyboard activation. No recent-match processing during initial render or refresh, beyond keeping a reference to the already-visible match rows. One detail row is created on demand, with no animation, no per-match cards, and no forced focus restoration.
- Click/tap any player row to show up to three latest recorded games by match date and match number, newest first, and combined kills. No average or best-match values in the disclosure. Zero-kill games are included. One row open at a time; closes when the board rerenders, including automatic refresh, mode/season/week changes. Weekly and seasonal scope remain separate.
- HTML 74,367 bytes, 2,964 bytes above V2.11.5-WB and 1,421 bytes below the reverted V2.11.6-PS. No SQL, new libraries, extra API requests or changes to certificate loading, appearance, security or refresh scheduling. Shared infrastructure/network bottlenecks have not been addressed in this targeted release.
- Checks: Node syntax validation and isolated Chromium with simulated Supabase records passed (initial loading, private season filtering, newest-three order, zero-kill and zero/one-game cases, touch and keyboard, one expanded panel, weekly/season/mode separation, refresh collapse, unchanged query count during interactions, 21 layout/viewport combinations at 375/768/1440 px without page overflow, no external requests or uncaught browser errors). Native iPad/iPhone/Android and live Supabase performance remain unverified.
- Deploy only index.html and CHANGELOG.md; keep certificate-studio-v2115.js, artwork and backgrounds unchanged. Prefer a separate preview branch before replacing main; rollback target V2.11.5-WB. Security audit remains paused at B7.4.

## V2.11.6-PS — Compact recent game insights (2026-12-08) — ROLLED BACK
- Deployment initially passed user checks; later reported severe phone loading delays. Reverted to V2.11.5-WB; user confirmed PS was responsible in the rollback comparison. Root cause not independently profiled. Do not deploy this version.
- Public standings rows expand to show up to three recorded games, newest match date and match number first, with individual kills and combined kills. No average or best-match metric in the disclosure; existing standings columns unchanged.
- One row open at a time, collapsed initially. Row click and keyboard-accessible player-name button; disclosure survives same-period refresh but closes on season/mode/week/board or authentication scope changes. Zero-kill games are included; no fabricated games for players with fewer than three records.
- Weekly details are limited to the selected Monday–Friday period, season details to the selected season and mode. Uses existing in-memory result rows only; no SQL, extra API calls, new dependencies or certificate module changes. Existing private archive protections retained.
- V2.11.5-WB is the confirmed stable baseline: CM reported phone/iPad loading restored, archive visibility controls working and certificate functionality good. Native device testing of this new candidate remains outstanding.
- Checks: JavaScript syntax and isolated Chromium tests passed using mocked Supabase data: newest-three sorting, zero kills, one/zero records, single expansion, keyboard activation, week/mode/view switching, same-scope re-render, frontend archive filtering, zero added requests, 21 layout/viewport combinations (375/768/1440 px), no uncaught browser errors. No production network calls or writes. Native Safari and live integration remain untested.
- Deploy only `index.html` and `CHANGELOG.md`; retain `certificate-studio-v2115.js`, artwork and backgrounds. Rollback point V2.11.5-WB. Security audit remains at B7.4.

## V2.11.5-WB — Public loading performance hotfix (2026-12-08)
- Incident: CM reported slow iPad and phone loading after V2.11.4-WB; desktop remained responsive. Exact network/device cause not established.
- Confirmed source bottleneck: the 30.77 MB startup HTML contained 48 embedded certificate artworks and 8 crown images, instantiated before initial leaderboard authentication/loading.
- Moved the certificate implementation and all original embedded art, byte-for-byte, into `certificate-studio-v2115.js`. The module loads only when the CM explicitly clicks Load awards, not during public or admin startup. Initial HTML reduced to 71,403 bytes (~99.77% smaller before transfer compression).
- Automatic public refresh now schedules the next poll after the previous poll finishes, with initial polling scheduled after initial authentication/loading. Manual refresh may still overlap other operations.
- Retained Monday–Friday weekly board, compact week labels, no future weeks, archive visibility controls, all seven layouts, existing artwork paths and existing security workflows. No new SQL or database writes. Existing archive visibility SQL must remain installed.
- Deployment: replace `index.html` and `CHANGELOG.md`, and add `certificate-studio-v2115.js` next to them. Keep the existing `artwork/` directory and background media.
- Checks: JavaScript syntax passed for both scripts; certificate code and embedded asset bytes preserved; isolated Node loader simulation passed (public guard, lazy request, failure/retry, successful dispatch, no duplicate module load). Chromium navigation blocked by environment policy; live browser, Supabase, iPad and phone tests outstanding. First certificate request still downloads the original large module; network fetch errors may have independent causes.

## V2.11.4-WB — Weekday competition & archive visibility (2026-12-08) — RELEASE CANDIDATE

- Simplifies week labels to `S1 | W1`, `S1 | W2`, etc. Numeric season names determine the season number; otherwise uses the season ID. Removes the explanatory line on normal weekly views; loading and error messages remain.
- Weekly competition now covers Monday–Friday in SAST, clipped to the season dates. Only current and previously started weeks are offered. Saturday/Sunday retain the latest started week until Monday; future weeks are not selectable. For Season 01, the intervals are 1–4, 7–11, 14–18, 21–25 and 28–31 December 2026.
- Weekend records, if any, remain in season standings and administrative history, but are excluded from weekly scores. This is a weekly reporting change, not a new database restriction on recording weekend results. Existing records are not modified or deleted.
- Adds `archive_public` to seasons, default false. Active seasons remain visible; archived seasons are private by default and the CM can explicitly publish or hide them in Manage seasons. Archive/restore transitions reset the flag. CM retains access to private archives including Certificate Studio; visitors and managers see active or published seasons in their season selector.
- Companion migration `archive-visibility.sql` restricts season SELECT and adds a restrictive match-result SELECT policy so direct anonymous and non-CM table reads cannot bypass the selector. Existing CM-only season management policy controls updates. This change does not redesign historical approval RPCs, which require separate security review; managers retain access to their own existing approval history.
- Clears selected private season and stale standings on authentication transition; frontend filtering also hides private archives from non-CM roles. No new artwork, dependencies, or weekly-switch network requests. Preserves original certificate code and embedded artwork byte-for-byte.
- JavaScript syntax validation passed. 11 extracted weekly-function checks and 6 mocked archive-control checks passed (17 total). Browser navigation was blocked by the isolated browser environment, so no full-browser pass is claimed. PostgreSQL migration and actual RLS enforcement have not been executed or verified; live mobile/desktop and CM/manager tests are required before production sign-off.
- Apply SQL before replacing the frontend; use the existing V2.11.3-WB as frontend rollback point. Database visibility changes remain until explicitly reverted. No production writes performed during development. Main security audit remains paused at B7.4.

## V2.11.3-WB — Weekly leaderboard (2026-12-07) — RELEASE CANDIDATE

- Built from the restored V2.11.1-UI frontend; retains UI.1 database compatibility and all earlier production security changes. Does not reintroduce the reverted UI2 appearance features.
- Adds a Season / Weekly leaderboard switch, a competition-week selector, weekly kills and participating-player counts, podium and rankings with kills, games, average and personal best. The seasonal view remains the initial view.
- Weeks run Monday–Sunday in Africa/Johannesburg time; first and last weeks are clipped to configured season dates. The current week is selected by default when opening the weekly board, with automatic rollover on subsequent renders/refreshes while following the current week. A historical selection is retained during same-season refreshes and switching views. Completed seasons default to their last week; future seasons to their first week.
- Week 01 of Season 01 is 1–6 December; Week 02 is 7–13 December; Week 03 is 14–20 December; Week 04 is 21–27 December; Week 05 is 28–31 December.
- Uses already-loaded season/mode match records and their stored `match_date`; no new database requests for changing board or week, no duplicate manager entries, no SQL or new dependencies. BR and MP remain independent. Pending approvals are not included; newly recorded or approved changes are reflected on subsequent data refresh.
- Only players with at least one recorded match in the selected week appear in weekly standings, including zero-kill matches and archived players with qualifying results. Weekly equal-kill ties are ordered by username and displayed as sequential ranks to match the podium; existing seasonal ranking conventions are unchanged. Past weekly standings are live recalculations, not frozen awards.
- For historical seasons without configured dates, the range is inferred from the earliest/latest recorded match date for the selected mode and clearly labelled; no results means no inferred weeks. Excessively long date ranges (over 36,600 days) display a validation message.
- Full-season data remains intact for admin history, daily tracker and Certificate Studio. Certificate code and embedded artwork preserved byte-for-byte; all seven layouts and existing appearance settings retained.
- Added 6,809 bytes to the stable HTML (~6.7 KiB); original large embedded artwork is unchanged. No new graphics or animation features. This is not the deferred performance refactor.
- JavaScript syntax check passed. Isolated Chromium tests with a mocked Supabase client: 20/20 checkpoints passed, including clipped weeks, SAST midnight rollover, ties, zero-kill participants, archived players, empty weeks, historical selection, separate modes, refresh changes, full-season admin history, daily tracker, no extra view-switch requests, and seven layouts at 390/820/1280px (21 combinations). No uncaught browser errors during those checks.
- Production deployment, real Supabase integration and native mobile/iPad Safari performance remain unverified. No production data modified. Retain the previous stable frontend as rollback point. Security audit remains paused at B7.4.

---

## 2026-12-03 — Production rollback to V2.11.1-UI.1

### Incident and recovery
- V2.11.2-UI introduced advanced appearance controls. After deployment, the CM reported slow mobile responsiveness, a `TypeError: Failed to fetch` message on mobile, and indefinite loading on iPad; desktop remained functional.
- The initial revert targeted `fd31f7d` (the premium layout upgrade) and encountered an `index.html` conflict. The unfinished revert was aborted; the working tree was confirmed clean before continuing.
- Verified that the parent of advanced appearance commit `3c5785d` contained `Ver. 2.11.1-UI`.
- Reverted `3c5785d` with `git revert --no-edit 3c5785d`, creating rollback commit `45df634`. The revert changed two files, completed without conflicts, and preserved Git history. No force-push or database reset was used.
- Following publication, the CM confirmed the website loads well again. This supports an association with the advanced appearance release; the exact performance or network failure mechanism has not been established. No independent post-rollback benchmark or full cross-device regression suite was recorded.

### Removed from the active frontend
- Independent main-panel transparency control.
- Background positioning presets and custom X/Y position controls.
- Background blur slider (0–20 px).
- Podium rank-change animations and their toggle.

### Retained in production
- Seven layouts, including Command Center and Elite Arena, six color themes, polished buttons/dropdowns and the existing background image/video URL and opacity controls.
- Existing background image, BR/MP standings, player and season management, CM/manager roles, approval workflows, Certificate Studio (48 designs and 144 HD artwork references), and earlier security patches.
- UI.1 database layout compatibility constraint allowing all seven layout identifiers.
- The UI2 SQL migration was applied successfully before deployment and deliberately **not reverted**. Its six added columns (`panel_transparency`, `background_position`, `background_x`, `background_y`, `background_blur`, `podium_animations`), associated constraints and column grants remain in Supabase. The restored frontend does not use these settings; CM-only RLS remains in place. No additional SQL is required for this rollback.

### Next planned work (not implemented)
- Freeze nonessential visual changes; retain the known-good frontend.
- Investigate frontend payload size, certificate lazy loading, background rendering and mobile/network reliability in isolation before another production release.
- Resume security audit at B7.4 (duplicate match submission protection); isolated adversarial writes, concurrency tests and restore testing remain outstanding.

---

## V2.11.2-UI — Advanced appearance (2026-12-03) — REVERTED

**Historical release only:** frontend withdrawn on 2026-12-03; its SQL migration remains installed. See rollback entry above.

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
