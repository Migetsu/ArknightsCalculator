# Project Progress

- **Task 62 — Banner Current/Next Fixed + Data Pipeline Restored (`fix/banner-effective-window`, `fix/handbook-pending-titles`, `fix/banner-upcoming-confirmed-global`):**
  - **Reported (2026-11-15):** `/gacha` showed an old placeholder Joint Operation pool as the current banner while the live crossover stayed in "upcoming"; the home countdown showed `00:00:00:00` with "STARTS TODAY".
  - **Root causes:** (1) a CN banner only counted as current when the dataset had confirmed Global dates, so its _estimated_ window (CN start + median lag) never promoted it; (2) the home widget took the first CN upcoming banner even after its estimate had passed; (3) the dataset was stale — the daily cron had failed since 2026-11-07 on `data:validate` (`char_4170_hdbell` profile title `驮兽接触经验` reached `en` as "official").
  - **Fixes:**
    - `getEffectiveGlobalWindow()` (shared) — confirmed Global dates, else CN start + lag.
    - Home widget picks the nearest banner whose effective start is still in the future; "STARTS TODAY" only for a same-day start.
    - `/gacha` promotes an estimated-live CN banner (and any CN banner with confirmed Global dates) to the global candidate set; `GachaBannerCard` gained a `globalWindow` prop for its lifecycle badge; `getUpcomingBanners` now keeps confirmed-Global-future banners.
    - `build-handbook.ts`: `toOfficialEnglish()` drops CJK tags so CN-only titles fall through to `[Pending Translation]`.
    - `update-data.yml`: data PRs are merged only after `gh pr checks --watch` reports green CI, instead of an unconditional auto-merge.
  - **Data refresh:** workflow_dispatch run produced PR #146 (upstream `b50a862…`) and merged it; `data/banners.json` is now built 2026-11-15 and carries confirmed Global dates for `LINKAGE_74_0_1` (2026-11-16 – 2026-11-30).
  - **Dataset pins refreshed:** banners (459 CN: 306 art, 153 no-art; 13 wiki names), stages 1 630, ranges 75, operators 440, skins 1 376 (87 CN-only), handbook files 438.
  - **Tests:** dashboard regression (passed estimate is skipped, next future banner with a real timer), `/gacha` estimated-live hero + no duplication, data-driven upcoming counts; `vitest` 123 files / 1 028 tests, gacha E2E 6/6, `eslint`, `typecheck`, `build` clean.

- **Task 61 — Farming Recommendations Are Now Executable (`fix/farming-craft-up-lp`):**
  - **Reported:** are the `/farming` recommended stages really optimal for the needed quantity?
  - **Audit:** independent recalculation against `data/penguin/us.json` plus a coverage replay through `resolveDemand`. Tier 2–4 picks were optimal, but plans under-covered raw Tier-1 demand (100 Orirock covered 3%, Blue Poison short 81 units, Amiya 47, Kal'tsit 216).
  - **Root cause:** the optimizer unrolled demand to Tier-1 and credited higher-tier drops as lower-tier equivalents — the reverse of Workshop crafting. Nothing can be crafted downward, so those plans could not be executed.
  - **Fix (`shared/utils/farming/optimize.ts`):** LP variables are now stage runs **and craft executions**, with one balance row per item (`docs/farming.md` §2). Crafting substitutes only upward; raw Tier-1 demand is farmed directly, higher-tier demand is crafted from the cheapest base stage. Integer rounding keeps the greedy residual cover and redundancy pruning, but verifies coverage with a top-down crafting pass.
  - **Store (`app/stores/farming.ts`):** the deficit handed to the optimizer is the planner's item-level demand (minus depot), not the unrolled Tier-1 deficit.
  - **Tests:** `optimize.test.ts` reworked for the new model (raw T1 farms directly, T3 demand crafts upward, Ka'tsit CN/US totals, CE-6/LS-6), plus a new end-to-end coverage test on Blue Poison that requires `resolveDemand` to report no missing materials. `tests/unit/stores/farming.test.ts` now asserts the crafting toggle via a higher-tier demand.
  - **Result:** Blue Poison 777 → 1 370 AP with full coverage, Amiya 2 664 → 2 974 AP, Kal'tsit 18 795 → 19 550 AP; remaining `uncoveredItems` are only items Penguin does not drop (chip packs, chip catalyst, module/data-supplement tokens).
  - **Docs:** `docs/farming.md` §1–§2 rewritten; `docs/farming-audit.md` §5 records the audit and the fix.

- **Task 60 — Scheduled Data Refresh Survives a Gemini Outage (`fix/translation-outage-skip`):**
  - **Symptom:** `Update Game Data` failed every day since 2026-11-07 with `[FAIL] Gemini request failed with HTTP 503: This model is currently experiencing high demand` after 8 retries, aborting the whole pipeline before the PR — so upstream data changes were never published.
  - **Root cause:** the translation step was the only non-optional part of the chain; any exhausted retry on a retryable upstream status propagated to a non-zero exit and killed the job.
  - **Fix (`scripts/data/translate-with-gemini.ts`):** new `isTransientGeminiFailure()` predicate (only `GeminiApiError.retryable`, i.e. 429/5xx/timeouts/network). In `--run` mode such a failure now prints `[SKIP] …` and exits `0`; configuration and payload errors (403, blocked prompt, schema) still exit `1`. `--check` keeps failing on an outage by design. `translate-missing --import` already treats an empty output directory as a no-op, so the pipeline continues to the rebuild, validation and PR steps.
  - **Tests:** `tests/unit/scripts/translate-with-gemini.test.ts` covers the transient vs fatal classification.
  - **Docs:** `docs/i18n-machine-translation.md` documents the skip contract.

- **Task 59 — Green CI: Data-Dependent Test Drift (`fix/data-test-drift`):**
  - **Symptom:** `main` had been red since 2026-10-31 (data sync PRs #135–#137): 13 unit tests across 7 files and the `/gacha` E2E test failed, which also blocked the Yostar fix PR.
  - **Root causes:**
    - Gacha tests pinned wall-clock-dependent banner ids (`DOUBLE_EN_42_0_2`), so every rotation broke them; the banner card derives its badge from `Date.now()` as well.
    - Dataset-integrity pins (art coverage, rate-up coverage, provenance counts, skin counts) were not updated by the data PRs.
    - `sources.config` test hardcoded the previous upstream commit hash instead of asserting EN/CN consistency.
    - `/gacha` E2E expected the retired banner title `Sealed With Time` and 11 upcoming cards instead of the 10 CN-window cards the page renders.
  - **Fix:**
    - `tests/unit/{shared,composables}/…`: fixed clock (`2026-11-01T12:00:00Z`, inside the committed `SPECIAL_EN_42_0_3` window) passed to `buildGachaPageData`; `tests/unit/pages/gacha.test.ts` freezes only `Date` via fake timers so the projection and the card badge agree.
    - `tests/unit/server/gacha-page-data.test.ts`: asserts the endpoint picks one of _today's_ active EN banners (via `getBannerLifecycleStatus`) instead of a fixed id.
    - `tests/unit/data/build-banners.test.ts`: dataset pins updated to the committed data (454 CN banners: 306 art / 148 no-art, 149 EN art, 400 EN rate-up, 188 global dates, 188 paired, provenance 187/10/1/256); the `meta.currentEnBanner` assertion is now an invariant (non-null, EN, present in `activeEnBanners`).
    - `tests/unit/schemas/skin.test.ts`: free 116, unknown 410, 71 CN-only skins.
    - `tests/unit/scripts/sources-config.test.ts`: asserts `en.commit === cn.commit` and a full 40-hex revision instead of a literal hash.
    - `tests/e2e/gacha.spec.ts`: derives the expected hero title from `data/banners.json` (membership in today's active EN set) and expects 10 upcoming cards.
  - **Verification:** full `vitest run` — 121 files, 1021 tests pass; `eslint`, `prettier --check`, `typecheck` clean.

- **Task 58 — Yostar Login Restored After the 2026-11 Game Update (`fix/yostar-network-config-override`):**
  - **Reported symptom:** any e-mail code produced `The game server returned data this build cannot read.` (`invalid_payload`) — the account could not be imported at all.
  - **Root cause:** the live `network_config` payload now lists two configs: `V074` (with the `network` map) and `V076` (`{"override": false}`, no `network`). `NetworkConfigSchema` required `network` on **every** entry of `configs`, so parsing failed before the `u8`/`account/login` steps. The code, the account and the credentials were never the problem.
  - **Fix (`server/utils/yostar.ts`):** `configs` is now `z.record(z.string(), z.unknown())`; only `configs[funcVer]` is validated with the new `NetworkEntrySchema`. Unknown/partial override entries are ignored instead of failing the whole login.
  - **Tests & Quality Gates:**
    - New regression test in `tests/unit/routes/yostar-proxy.test.ts` ("ignores partial override configs that carry no network map"); confirmed it fails against the previous schema and passes with the fix. 21/21 tests in the file pass.
    - `eslint`, `prettier --check`, `typecheck` clean.
    - **Live verification 2026-11-12:** real `/api/yostar/login` against the owner's account returned `ok: true` — 134 operators, 97 depot items, doctor level 76, LMD 2 873 167, Orundum 94 665, Originite Prime 79, `unknownOperators: 0`, `unknownItems: 0`, `skippedEntries: 0`. Session token minted (not logged).
  - **Docs:** `docs/yostar-sync.md` §2 documents the partial-override shape and the validation rule.

- **Task 57 — Dynamic Banner Lifecycle, Gacha Active Pool Resolution & Spark Sync (`fix/banner-lifecycle-and-spark-sync`):**
  - **Diagnosed Issues Reported by User:**
    - On Home Dashboard (`index.vue`), `SPARK` displayed `24 / 300` despite the limited banner (_Sealed With Time_ — Kal'tsit Esperanta & Closure) having ended on Oct 28.
    - Cause 1: `activeBannerPulls` had a generic fallback that looped over depot for any `LMTGS_COIN_*` item and returned its count, causing past/expired event tokens to show as current spark even when no limited banner is running.
    - Cause 2: `activeBannerPulls` did not verify whether the banner lifecycle status is currently `'active'`.
    - Cause 3: On `/gacha`, `GachaBannerCard.vue` had `if (props.banner.isActive) return 'active'` overriding the real wall clock. Since `banners.json` was generated when the banner was running, `props.banner.isActive` remained `true`, causing the card to display `ACTIVE NOW` instead of `ENDED` after Oct 28.
    - Cause 4: `scripts/data/build-banners.ts` had a timestamp freeze (`if (!options.now && !process.env.UPDATE_DATA)`), reusing `meta.generatedAt` from the existing file and preventing local and CI runs from updating banners.
    - Cause 5: Automated upstream sync workflow (`.github/workflows/update-data.yml`) was scheduled only weekly (`0 4 * * 1`) instead of daily.
  - **Implemented Solution:**
    - `shared/utils/gacha/index.ts`: Updated `getBannerLifecycleStatus` to accurately evaluate `effectiveEndMs` (using `endTime`, `endIso`, or end of `globalEndDate`), correctly returning `'ended'` once the banner has concluded.
    - `app/components/gacha/GachaBannerCard.vue`: Removed the hardcoded `if (props.banner.isActive) return 'active'` short-circuit so lifecycle status dynamically respects dates.
    - `app/pages/index.vue`: Restricted `activeBannerPulls` strictly to active limited banners (`ruleType === 'LIMITED'` and `getBannerLifecycleStatus(banner) === 'active'`). Removed the generic expired depot coin loop. When no limited banner is active, `SPARK` safely displays `0 / 300`.
    - `shared/utils/gachaPageData.ts`: Dynamically resolves the currently active Global banner (`DOUBLE_EN_42_0_2`), falling back to `null` if none are active.
    - `scripts/data/build-banners.ts`: Removed the default timestamp freeze; `npm run data:banners` now builds against `Date.now()`.
    - `.github/workflows/update-data.yml`: Updated cron schedule to daily (`0 4 * * *`) to automatically check for upstream updates, run the Gemini machine translator (`data:translate:all`), update banner statuses, and open/merge PRs.
  - **Tests & Quality Gates:**
    - Added unit test in `tests/unit/pages/index-banner.test.ts` verifying that an ended limited banner displays `0 / 300` even with depot tokens, and active limited banners properly count spark.
    - All 121 test files, 1020 unit tests passed.
    - `npm run i18n:check` (791 keys), `npm run lint` (0 errors), `npm run typecheck` (0 errors), `npm run data:validate` (0 errors), `npm run build` (clean build) all passed.

- **Task 56 — Material Breakdown Table Padding, Margins & Column Rebalancing (`fix/farming-breakdown-padding-and-margins`):**
  - **Diagnosed Visual Crowding on `/farming`:**
    - Diagnosed user-reported issue where the `ITEM` column on the left and `TO FARM` column on the right were jammed flush against the edges of the card, while names like "Compound Cutting Fluid" prematurely truncated despite wide empty space in the middle.
    - Cause 1: Previous attempt used flush edge padding (`padding-left: 0` and `padding-right: 0`), completely stripping internal margins from outer cells.
    - Cause 2: Previous attempt allocated 66% of the table width to numbers (`34% / 23% / 17% / 26%`), squeezing `ITEM` into just 34% and pushing right-aligned `TO FARM` numerals to the far right border.
  - **Implemented Balanced Padding & Fluid Column Widths (`FarmingDeficitTable.vue`, `farming.vue`):**
    - Restored generous cell padding (`padding: var(--space-xs) var(--space-sm);` on desktop, `var(--space-xs) 4px;` on mobile) with dedicated outer margins (`padding-left: var(--space-sm);`, `padding-right: var(--space-sm);`).
    - Restored standard card padding (`padding: var(--space-lg);` on desktop, `padding: var(--space-md);` on mobile).
    - Rebalanced column proportions: `ITEM: 44%`, `NEED: 19%`, `HAVE: 16%`, `TO FARM: 21%` on desktop (mobile: `35% / 23% / 17% / 25%`). Long names like "Strategic Battle Record" and "Crystalline Component" now display in full without truncation on desktop, with zero empty voids and clean spacing between all columns.
  - **Tests & Quality Gates:**
    - Visual inspection verified via Playwright screenshots at 1280px, 1024px, and 360px: comfortable breathing margins, balanced layout, no truncation of common names.
    - Quality gates passed: `i18n:check` (791 keys), `lint` (0 errors), `typecheck` (0 errors), `test` (121 files, 1018 tests), production `build`.
    - Pull Request #133 autonomously squash-merged into `main`.

- **Task 55 — Eliminate Horizontal Scrolling & Optimize Material Breakdown Table Layout (`fix/farming-breakdown-table-no-overflow`):**
  - **Identified Root Causes of Table Overflow on `/farming`:**
    - Diagnosed the user-reported issue where the `Material breakdown` table had a horizontal scrollbar and clipped the right edge of numbers in the `TO FARM` column:
    - Root Cause 1 (`overflow-x: auto;`): `.farming-deficit-table` had an explicit horizontal scroll container, displaying scrollbars whenever content exceeded width.
    - Root Cause 2 (`table-layout: auto`): In standard CSS tables without fixed layout, `text-overflow: ellipsis` on table-cells never triggers because cells expand intrinsically to fit long names (e.g. "Strategic Battle Record" took 270px, leaving only 220px for the 3 number columns).
    - Root Cause 3 (Excessive Padding): Cell horizontal padding was `var(--space-sm)` (12-16px per cell), consuming ~96px just for padding across 4 columns. Card padding was also `var(--space-lg)` (24px each side).
  - **Implemented Fixed Table Layout & Fluid Proportions (`FarmingDeficitTable.vue`, `AkItemIcon.vue`, `farming.vue`):**
    - In `FarmingDeficitTable.vue`:
      - Replaced `overflow-x: auto;` with `overflow: hidden;`.
      - Applied `table-layout: fixed; width: 100%;` to force strict 100% card width adherence and enable clean CSS text truncation with ellipsis.
      - Allocated optimized column percentages: `ITEM: 34%`, `NEED: 23%`, `HAVE: 17%`, `TO FARM: 26%`.
      - Reduced cell padding to `var(--space-xs) 4px;` with edge flushes (`padding-left: 0` for Item, `padding-right: 0` for Remaining).
      - Resized `AkItemIcon` from 36px to 32px (added `32` to `AkItemIconSize` union in `AkItemIcon.vue`).
      - Added native `title` attribute on item names so full names are visible on hover/touch.
      - Scaled numbers to 11px tabular mono on screens `<= 480px` to comfortably accommodate multi-million values.
    - In `app/pages/farming.vue`:
      - Adjusted desktop grid split from `3fr 2fr` to `1.3fr 1fr` (56.5% / 43.5%), giving the sidebar ~40px more width.
      - Reduced breakdown card padding from `24px` to `16px` (`padding: var(--space-md);` and `var(--space-md) var(--space-sm)` on mobile).
  - **Tests & Quality Gates:**
    - Visual inspection verified via Playwright screenshots at 1280px, 1024px, and 360px: zero scrollbars, zero clipping, perfect alignment.
    - Layout sanity e2e test passed across all viewports (360px, 768px, 1024px, 1440px, 1920px).
    - Quality gates passed: `i18n:check` (791 keys), `lint` (0 errors), `typecheck` (0 errors), `test` (121 files, 1018 tests), production `build`.
    - Pull Request #132 autonomously squash-merged into `main`.

- **Task 54 — Farming Deficit Table "Need" Column & LMD Run Calculation Clarity (`fix/farming-breakdown-need-column-clarity`):**
  - **Diagnosed User-Reported Question Regarding Farming Runs & Depot Holdings:**
    - Diagnosed the user-reported confusion on the `/farming` page: The user observed CE-6 recommending 275 runs (`2,750,000 LMD`), while the `Material breakdown` table showed `HAVE: 946,183` and `TO FARM: 2,747,531`. The user suspected that the farm planner was calculating runs for the total plan without deducting their existing 946k LMD.
    - Verified exact user account data in Supabase:
      - Active plans: Eyjafjalla the Hvít Aska (1,634,796 LMD) + Angelina the Mellow Wish (761,409 LMD) + Thumpy (1,061,409 LMD) + Workshop material crafting costs (236,100 LMD) = **3,693,714 LMD total required**.
      - In depot (`HAVE`): **946,183 LMD**.
      - Remaining deficit (`TO FARM`): 3,693,714 - 946,183 = **2,747,531 LMD**.
      - CE-6 runs: `Math.ceil(2,747,531 / 10,000) = 275 runs` (`2,750,000 LMD`).
      - Confirmed that the depot was ALREADY fully deducted: Without depot LMD, CE-6 would require **370 runs** (`3,700,000 LMD`). The user's depot saved 95 runs and 3,420 sanity.
    - Identified UI Ambiguity: Unlike `/planner` (which has 3 columns: `NEED`, `HAVE`, `MISSING`), `/farming`'s `Material breakdown` table omitted the `NEED` column and only displayed `HAVE` and `TO FARM`. Users naturally assumed `TO FARM` was the total plan requirement rather than the net deficit.
  - **Implemented "Need" Column in Farming Material Breakdown (`app/components/farming/FarmingDeficitTable.vue`, `app/pages/farming.vue`, `i18n/locales/en.json`):**
    - In `i18n/locales/en.json`: added `"breakdownColumnNeed": "Need"`.
    - In `FarmingDeficitTable.vue`: added optional `total?: number` field to `FarmingDeficitItem` interface, added `<th>Need</th>` column, and styled numeric need cells with subtle text color (`--color-text-secondary`).
    - In `app/pages/farming.vue`: computed `total` for all breakdown items (`baseLmd + craftLmd` for LMD, `count + have` for materials), presenting `NEED`, `HAVE`, and `TO FARM` side-by-side (`NEED - HAVE = TO FARM`).
  - **Tests & Quality Gates:**
    - Updated unit tests in `tests/unit/components/farming/FarmingDeficitTable.test.ts` to assert `Need` column header and numerical values.
    - Verified all gates: `i18n:check` (791 keys valid), `lint` (0 errors), `typecheck` (0 errors), `test` (121 test files, 1018 tests passed), and production `build`.
    - Pull Request #131 merged autonomously into `main` after Vercel preview and GitHub Actions CI passed.

- **Task 53 — Banner Schedule Rate-Up Operators Elite 2 Avatar Quality & Crisp Rendering (`fix/banner-rateup-avatars-quality`):**
  - **Identified Root Causes of Low Quality Avatars on Banner Schedule:**
    - Diagnosed the user-reported issue: On `/gacha` banner cards (such as Orienteering #7), operator avatars appeared low quality, pixelated, and awkwardly posed compared to the official banner artwork.
    - Root Cause 1 (E0 vs E2): Operators were rendered using their default recruitment base avatar (`char_4010_etlchi.png`) instead of their promoted Elite 2 artwork (`char_4010_etlchi_2.png`), which features high-contrast, crystal-clear line art matching the banner illustration.
    - Root Cause 2 (Avatar Size & Squeezing): Primary 6★ avatars were rendered at 56px inside large card containers, leaving excessive empty space while shrinking operator faces down to 38-40px.
    - Root Cause 3 (Scaling Artifacts): Image scaling in `AkAvatar` lacked subpixel hardware-accelerated smoothing (`transform: translateZ(0); backface-visibility: hidden; image-rendering: auto;`).
  - **Implemented Elite 2 Avatar Variant Support & Visual Polish (`shared/utils/resolveAsset.ts`, `app/components/ui/AkAvatar.vue`, `app/components/gacha/GachaRateUpOps.vue`):**
    - In `shared/utils/resolveAsset.ts`: added support for `options.variant` in `avatar` kind with fallback chain (`_2.png` -> base `.png`). Low-rarity operators (1-3★) skip nonexistent `_2` variants.
    - In `app/components/ui/AkAvatar.vue`: added `variant?: string` prop and forwarded it to `resolveAsset`. Added GPU-accelerated antialiasing.
    - In `app/components/gacha/GachaRateUpOps.vue`: enabled `variant="2"` for all rate-up operators, increased 6★ avatars to `64px`, 5★ avatars to `56px`, and secondary 6★ avatars to `52px`. Increased grid gap to `12px` and added smooth hover brightness transition (`brightness(1.08)`).
    - Preserved `loading="lazy"` and `decoding="async"`, ensuring zero impact on initial page load performance or data transfer.
  - **Tests & Quality Gates:**
    - Added unit tests in `tests/unit/shared/resolveAsset.test.ts` for Elite 2 avatar candidate generation with fallback and low-rarity skip.
    - Added unit test in `tests/unit/components/ui/AkAvatar.test.ts` verifying Elite 2 avatar resolution.
    - Verified all quality gates: `i18n:check` (790 keys valid), `lint` (0 errors), `typecheck` (0 errors), `test` (121 test files, 1018 tests passed), and production `build`.
    - Pull Request #128 merged autonomously into `main` after all CI checks (Code Quality, E2E Smoke Tests, Vercel Preview) passed.

- **Task 52 — Yostar Sync Active Banner Rolls Mapping & Spark Pulls Made Input in Gacha Calculator (`fix/yostar-sync-banner-pulls-and-spark`):**
  - **Identified Root Causes of Missing Active Banner Rolls:**
    - Diagnosed the user-reported issue: After performing Yostar account sync, the user had ~22 rolls already made on the active limited banner ("Sealed With Time"), but the site still showed `SPARK: 0 / 300` on the Home Dashboard and 0 pulls made in the Gacha Calculator.
    - Root Cause 1: In the Arknights game server payload (`syncData`), pulls made on active limited banners are stored in `root.gacha.limit[poolId].poolCnt` (and `root.gacha.lmtgs` / `root.exgachadata`), NOT in `root.inventory`. Previously, `mapYostarSync` only parsed `root.troop`, `root.status`, and `root.inventory`, completely omitting `root.gacha`.
    - Root Cause 2: In `RawInventorySchema`, item IDs that did not match standard material items were filtered out unless explicitly permitted.
    - Root Cause 3: In `GachaCalculator.vue`, there was no Treasury input or display for pulls already made / Headhunting Data Contracts on the selected limited banner.
  - **Implemented Active Banner Pulls Extraction (`shared/utils/yostar/index.ts`, `server/utils/yostarRoutes.ts`):**
    - In `server/utils/yostarRoutes.ts`, built `bannerToLmtgsid` lookup map from `data/banners.json` (`poolId` / `pairedBannerId` -> `lmtgsid`) and passed it to `mapYostarSync` context.
    - In `shared/utils/yostar/index.ts`, parsed `root.gacha.limit`, `root.gacha.lmtgs`, and `root.exgachadata`. Extracted `poolCnt` and mapped each pool to its corresponding commemorative coin (`LMTGS_COIN_...`), setting `items[coinId] = Math.max(items[coinId] ?? 0, pulls)`. Allowed `LMTGS_COIN_...` items through inventory filtering.
  - **Implemented Pulls Made Treasury Input (`app/components/gacha/GachaCalculator.vue`, `i18n/locales/en.json`):**
    - Added reactive `bannerPullsMade` state synchronized with `depotStore.items[props.banner.lmtgsid]`.
    - Added an interactive 5th Treasury cell with `AkItemIcon` and `AkStepper` (min: 0, max: 300, step: 1) styled with amber spark accent `&__treasury-cell--spark`.
    - Allowed manual adjustments in the calculator to persist to `depotStore.setItemCount()`, seamlessly syncing to Supabase CloudSync and reflecting immediately in Home Dashboard `SPARK: X / 300`.
  - **Tests & Quality Gates:**
    - Added unit test in `tests/unit/shared/yostar/mapSyncData.test.ts` verifying `mapYostarSync` correctly extracts `poolCnt` into `items['LMTGS_COIN_7301']`.
    - Added unit test in `tests/unit/components/gacha/GachaCalculator.test.ts` verifying rendering of the pulls made treasury cell and reactive updates to `depotStore`.
    - Passed all quality gates: `i18n:check` (790 keys valid), `lint` (0 errors), `typecheck` (0 errors), `test` (121 test files, 1015 tests passed), and production `build`.

- **Task 51 — Dynamic Active Plans, Treasury Pulls & Active Banner Commemorative Spark Counter (`fix/dashboard-banner-pulls-and-active-plans`):**
  - **Identified Root Causes of 0 Values on Dashboard & Gacha Calculator:**
    - Diagnosed the user-reported issue: `ACTIVE PLANS: 0`, `PULLS: 0`, and `SPARK: 0 / 300` metric cards on the Home Dashboard (`app/pages/index.vue`) displayed hardcoded zeroes from `DEMO_DASHBOARD_DATA` instead of reading live user state.
    - Diagnosed that pulls already made on the active limited banner were not tracked in either the Dashboard spark counter or the Gacha Calculator (`app/components/gacha/GachaCalculator.vue`).
  - **Implemented Active Plans & Currency Pulls Integration (`app/pages/index.vue`):**
    - Connected `activePlansCount` computed property to `plannerStore.plans.length`, falling back to demo state only when demo mode is active.
    - Connected `totalAvailablePulls` computed property using `calculateTotalPulls` from `depotStore` currencies (Orundum, Originite Prime) and headhunting permits (single and ten-roll permits).
    - Initialized `depotStore.init()` in `onMounted()`.
  - **Implemented Commemorative Coins (`lmtgsid` / `LMTGS_COIN_...`) Spark Tracking:**
    - In Arknights, every pull made on a limited banner awards 1 Headhunting Data Contract (commemorative coin `LMTGS_COIN_...`). Any commemorative coin in `depotStore.items` is the exact 1:1 count of pulls already performed on that banner.
    - On Home Dashboard (`index.vue`): `activeBannerPulls` and `sparkCurrent` dynamically read `lmtgsid` for current Global banner (`gachaData.currentEnFullBanner.lmtgsid`), active server banner, or any `LMTGS_COIN_*` item held in depot, displaying `SPARK: X / 300`.
    - In Gacha Calculator (`GachaCalculator.vue`): Added `activeBannerPulls` to `totalPullsWithActiveBanner`, updating spark progress bar, rate-up probability curve, milestone active states, and displaying a tactical notice badge `[ PULLS MADE ]` with localized notice `alreadyPulledNotice`.
  - **Tests & Quality Gates:**
    - Added unit test in `tests/unit/components/gacha/GachaCalculator.test.ts` verifying commemorative coin spark progress and pulls made notice.
    - Added 3 unit tests in `tests/unit/pages/index.test.ts` for `ACTIVE PLANS`, `PULLS`, and `SPARK` dashboard metric cards.
    - Verified all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (121 test files, 1012 tests passed), and production `build`.
    - Pull Request #126 merged autonomously into `main` after all CI checks (Code Quality, E2E Smoke Tests, Vercel Preview) passed.

- **Task 50 — Fix Home Dashboard Banner Countdown & Date Range Alignment (`fix/dashboard-banner-countdown-alignment`):**
  - **Identified Root Causes of Misaligned Countdown on Home Dashboard (`index.vue`):**
    - Diagnosed the user-reported contradiction: banner Orienteering #7 was displayed on the gacha page as `STARTS TODAY` (estimated Global date `Oct 25, 2026`), but the home dashboard countdown displayed `24 DAYS 19 HRS 04 MIN 41 SEC` and an impossible date range `Oct 25, 2026 – May 28, 2026`.
    - Cause 1: `if (!Number.isNaN(parsed) && parsed > Date.now())` evaluated to false when `parsed <= Date.now()` (i.e. the banner's start date has arrived today), which caused `targetTimestamp` to retain the fallback mockup demo timestamp `24 days 19 hours 04 minutes 41 seconds`.
    - Cause 2: `endDateStr` fell back to `b.cnEndDate` (`May 29, 2026`) instead of calculating `estStart + durationDays` (`Nov 8, 2026`), displaying an end date 5 months before the start date.
  - **Resolved Countdown & Projection Logic (`app/pages/index.vue`):**
    - Assigned `targetTimestamp = parsed` directly when valid and added `isStartsToday = targetTimestamp > 0 && targetTimestamp <= Date.now()`.
    - When `isStartsToday` is true, the home dashboard displays `00 DAYS 00 HRS 00 MIN 00 SEC` and an `AkBadge` `[ STARTS TODAY ]`.
    - For estimated Global banners without a published EN end date, `endDateStr` is now accurately projected forward by `b.durationDays` (default 14 days) from the estimated start date.
  - **Tests & Quality Gates:**
    - Added unit test in `tests/unit/pages/index-banner.test.ts` verifying date projection without backwards CN dates and 0-days countdown with `STARTS TODAY` badge.
    - Verified all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (121 test files, 1008 tests passed), and production `build`.
    - Pull Request #125 merged autonomously into `main` after all CI checks and Vercel preview passed.

- **Task 49 — Farming Inventory Calculation Audit, Upcoming Gacha Countdown Badges & Real-Time Home Countdown (`feat/farming-runs-gacha-upcoming-home-countdown`):**
  - **Farming Runs Inventory Audit & Analysis (`useFarmingStore`, `resolveDemand`, `optimizeFarming`):**
    - Audited full pipeline of how inventory affects recommended stage runs. Confirmed that depot inventory directly reduces farming demand hierarchically from T5 down to T1 before running the Simplex LP optimization. Only the net deficit (`rawDeficit`) is passed into `optimizeFarming()`, directly reducing runs per stage.
  - **Gacha Page Upcoming Banner Countdown Badges (`GachaBannerCard.vue`, `en.json`):**
    - Implemented `daysUntilBanner` and `daysUntilText` for all banners with `lifecycleStatus === 'upcoming'` based on target start date (Global confirmed/estimated date or CN date depending on `dateMode`).
    - Added clean tactical badge `.gacha-banner__countdown-badge--days` (`IN ~{days} DAYS`, `IN ~1 DAY`, or `STARTS TODAY`) alongside `UPCOMING`.
    - Added localized strings in `i18n/locales/en.json` (`startsToday`, `inOneDay`).
    - Added unit tests in `tests/unit/components/gacha/GachaBannerCard.test.ts`.
  - **Home Page Real-Time Countdown Timer (`index.vue`):**
    - Connected `app/pages/index.vue` to `useGachaPageData()` to display actual upcoming banner title and date range instead of static demo mockup.
    - Added seconds countdown box (`SEC`) to `.dashboard-page__countdown-row` so users see the timer dynamically ticking down in real time every second.
    - Optimized timer with `document.visibilitychange` listener to instantly recalibrate when tab becomes active.
    - Updated unit test in `tests/unit/pages/index.test.ts`.
  - **Tests & Quality Gates:**
    - Passed all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (120 test files, 1006 tests passed), `test:e2e` (all 7 smoke & gacha tests passed), and production `build`.

- **Task 48 — Machine Translation for CN Items & End-to-End Update Pipeline Automation (`feat/items-gemini-translation-and-ci-automation`):**
  - **Identified CN Untranslated Items & Build Gap (`build-items.ts`, `translate-missing.ts`):**
    - Diagnosed that `scripts/data/build-items.ts` was not using `resolveLayeredI18nString` or `loadI18nLayersContext()`, falling back directly to raw Chinese names (`source: 'zh'`) for 51 CN-only items (new T3/T4 materials, operator tokens, kernel tokens, vouchers, currencies).
    - `translate-missing.ts` did not include item strings in its extraction, batching, or import pipelines.
  - **Implemented Item Translation Pipeline (`translate-missing.ts`, `mt-batch.ts`, `mt-prompt.ts`, `build-items.ts`):**
    - Added `item_name` to `UNTRANSLATED_TYPES` in `mt-batch.ts` and `translate-missing.ts`.
    - Added translation instructions for materials, currencies, and tokens (`<Operator>'s Token`, `<Operator>'s Kernel Token`) to `mt-prompt.ts`.
    - Implemented `collectUntranslatedFromItems()` in `translate-missing.ts` with contextual glossary lookup across items, terms, and operators, deduplicating identical Chinese names (51 instances -> 50 unique templates).
    - Updated `build-items.ts` to integrate `loadI18nLayersContext()`, `createI18nTracker()`, and `resolveLayeredI18nString()`, mapping items to `item.${id}.name`.
  - **Translation Execution & Dataset Rebuild:**
    - Translated all 50 unique templates using `gemini-3.5-flash-lite` (100% completion, 0 quarantined).
    - Imported 51 keys into `data/i18n/machine/items.json`.
    - Rebuilt `data/items.json` via `npm run data:items`: all 51 CN items now have English machine translations (`source: 'machine'`), with 0 CJK characters in `name.en`.
    - Verified data integrity via `npm run data:validate` (100% valid referential integrity).
  - **Full Automation for Future Updates (`.github/workflows/update-data.yml`, `update-penguin.yml`):**
    - Diagnosed critical pipeline ordering gap in `update-data.yml`: previously `npm run data:translate:all` ran after dataset builders, but datasets were not re-run afterwards, leaving translated strings unbaked.
    - Added automated dataset re-run step (`Rebuild datasets with machine translations`) right after `data:translate:all` in `update-data.yml` for items, constants, operators, handbooks, skins, and banners.
    - Configured default model `gemini-3.5-flash-lite` in workflow and updated `.env.example`.
    - Added automatic PR auto-merge step via `gh pr merge --auto --squash` so that weekly scheduled update PRs automatically merge into `main` once all CI checks pass.
  - **Tests & Quality Gates:**
    - Created unit test `tests/unit/data/translate-items.test.ts` for item string extraction, deduplication, and existingKeys filtering.
    - Passed all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (120 test files, 1003 tests passed), and production `build`.

- **Task 47 — Machine Translation for Operator Dossiers & Handbooks via Gemini API (`feat/handbook-gemini-translation`):**
  - **Identified Cause of `[Pending Translation]` in Dossiers:**
    - Operator dossiers (`data/handbook/`) were introduced in Task 25, while the initial machine translation pipeline (Task 17–18) only covered `data/operators/`, `data/skins.json`, and `data/banners.json`. `scripts/data/translate-missing.ts` previously did not scan or extract handbook strings.
    - 27 CN-exclusive / unlocalized operators (e.g. Makoto Yuki, Aigis, Yukari Takeba, Angelina alter, Orchid alter, Lancet-2 passability, etc.) were displaying `[Pending Translation]` across biographical profiles, medical exams, and operator lore stories.
  - **Handbook Translation Extraction & Deduplication (`translate-missing.ts`, `mt-batch.ts`, `mt-prompt.ts`):**
    - Added 5 new untranslated types to pipeline: `handbook_profile`, `handbook_exam`, `handbook_story_title`, `handbook_story_text`, `handbook_info_name`.
    - Implemented `collectUntranslatedFromHandbook()` in `translate-missing.ts` to parse raw handbook tables, mapping profile/exam fields to canonical keys (`handbook.${charId}.${sectionType}.${canonicalKey}`) and stories to indexed keys (`handbook.${charId}.story.${i}.title`, `handbook.${charId}.story.${i}.text`).
    - Smart template deduplication grouped identical Chinese strings across multiple operators (e.g. standard exam ratings "普通" / "标准") into shared translation items, reducing 459 total instances down to 191 unique prompt templates.
    - Updated `mt-prompt.ts` with Arknights handbook lore and biographical style guidelines.
    - Configured model to `gemini-3.5-flash-lite` in `.env` and adjusted CJK ideograph regex in `mt-run.ts` to prevent false quarantine of valid English text containing lenticular brackets (`【...】`).
  - **Translation Execution & Handbook Dataset Rebuild:**
    - Executed batch translation across all 191 templates (100% translation completion, 0 quarantined).
    - Imported 459 resolved handbook keys into `data/i18n/machine/handbook.json`.
    - Rebuilt `data/handbook/` via `npm run data:handbook`: 432 operator dossiers generated with 0 `[Pending Translation]` placeholders and 0 CJK characters in English fields.
    - Verified data integrity via `npm run data:validate` (100% valid referential integrity).
  - **Tests & Quality Gates:**
    - Created unit test `tests/unit/data/translate-handbook.test.ts` for handbook string extraction, deduplication, and existingKeys filtering.
    - Updated `tests/unit/shared/handbook.test.ts` and `tests/unit/components/operators/AkOperatorDossierPanel.test.ts` to verify `source: 'machine'` and `MT` translation badges.
    - Passed all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (119 test files, 1000 tests passed), and production `build`.

- **Task 46 — Cloud Sync Conflict Elimination & Overwrite Prevention (`fix/cloud-sync-conflict-elimination`):**
  - **Eliminated Cloud Data Conflict Modal & Dialogs (`useCloudSync.ts`, `default.vue`):**
    - Removed false conflict detection modal ("Cloud Data Conflict") across all devices. For a single-user companion app, cloud save in Supabase is the canonical source of truth.
    - Updated `syncUserData()` in `useCloudSync.ts` to automatically pull and apply canonical cloud data directly to local stores (`applyCloudDataToLocalStores`) whenever cloud data exists.
    - Completely removed `isConflictModalOpen`, `conflictDateString`, `handleUseCloud`, `handleUseLocal`, and `<AkModal v-model="isConflictModalOpen">` from `app/layouts/default.vue`.
  - **Fixed Race Condition Auto-sync Overwrite & Data Loss Bug (`useCloudSync.ts`, `default.vue`):**
    - Diagnosed critical data loss mechanism: on fresh devices or page loads, `syncUserData()` was unawaited (`void syncUserData()`) while `setupAutoSync()` immediately started watching local stores. As uninitialized empty local stores (`items: {}`, `currencies: 0`, `plans: []`) triggered the watcher, a debounced push occurred after 1000ms. If the conflict modal was open or data was in-flight, auto-sync pushed the empty stores to Supabase, overwriting cloud data with 0s and wiping user plans and inventory!
    - Introduced `isInitialSyncDone: Ref<boolean>` in `useCloudSync.ts`. Auto-sync watchers in `setupAutoSync` and `startAutoSync` are strictly blocked (`if (!isInitialSyncDone.value) return`) until initial pull and local store hydration are completed.
    - Added in-flight promise locking (`inFlightSync`) in `syncUserData()` to prevent duplicate concurrent network requests and state collisions when multiple triggers occur during authentication.
    - Increased auto-sync debounce from 1000ms to 1500ms and ensured `isApplyingCloudData` guard prevents echo updates.
    - Removed unused `AkModal` and `AkButton` component imports from `app/layouts/default.vue` root layout.
  - **Tests & Quality Gates:**
    - Updated unit test `tests/unit/composables/useCloudSync.test.ts` to verify that `syncUserData` seamlessly applies cloud data even when local device has differing data, pushes local data when cloud is empty, and toggles `isInitialSyncDone`.
    - Updated `tests/unit/components/sync/SyncAccountModal.test.ts` with `isInitialSyncDone: ref(true)`.
    - Passed all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (118 test files, 997 tests passed), `test:e2e` (all 42 layout sanity tests + 4 depot tests passed), and production `build`.

- **Task 45 — Initial Load Main Thread Freeze and Header Menu Button Flash (`perf/initial-load-freeze-and-header-menu`, PR #120):**
  - **Header Menu Desktop Flash & Visibility Bug (`AkHeader.vue`, `main.scss`):**
    - Diagnosed layout race condition: on desktop screens (>= 1024px), `.ak-header__burger` (the `= Menu` button) appeared and flashed during initial page load alongside the full horizontal navigation bar.
    - Root cause: `.ak-button`'s scoped rule (`display: inline-flex`) competed at equal specificity `(0, 2, 0)` with `AkHeader`'s scoped `@include mq(lg) { display: none; }`, and SSR HTML rendered the button prior to component scoped CSS evaluation.
    - Added a critical responsive rule in `app/assets/styles/main.scss` under `@include mq(lg) { .ak-header__burger, .layout-default__burger { display: none !important; } }` and updated `AkHeader.vue` with `display: none !important;`, ensuring the toggle cannot render on desktop from the very first frame.
  - **Main Thread Freeze & Initial Hydration Optimization (`app/pages/index.vue`, `AkHeader.vue`, `default.vue`):**
    - Removed static 218 KB `data/operators-index.json` import from `app/pages/index.vue`. Converted to an on-demand dynamic import (`import('~/../data/operators-index.json')`) that only loads if the user actually has active plans (`plannerStore.plans.length > 0`). For fresh visitors or users without plans, 218 KB of JSON is eliminated from the entry bundle, avoiding synchronous instantiation of 434 operator objects into a Map during initial hydration.
    - Migrated `SyncAccountModal` (1,127 lines) to `defineAsyncComponent` with `v-if="isSyncModalOpen"` in both `AkHeader.vue` and `index.vue`, removing heavy authentication and synchronization code from the initial page payload until the modal is actually opened.
    - Optimized `setupAutoSync` in `app/layouts/default.vue`: replaced synchronous `JSON.stringify(...)` in the watcher getter with direct reactive store references `[() => plannerStore.plans, () => depotStore.items, ...]`, avoiding repetitive JSON serialization on every reactive tick.
  - **E2E & Quality Gates:**
    - Updated `tests/e2e/responsive.spec.ts` to assert that `.layout-default__burger` is strictly hidden on desktop viewports (>= 1024px).
    - Verified all 42 layout sanity tests (`tests/e2e/layout-sanity.spec.ts`), header alignment tests (`tests/e2e/header-align.spec.ts`), and responsive tests (`tests/e2e/responsive.spec.ts`).
    - Passed all quality gates: `lint` (0 errors), `typecheck` (0 errors), `test` (118 test files, 995 tests passed), and production `build`. Autonomous squash merge to `main` via PR #120.

- **Task 44 — Gacha Pity Modal Dialog & Pulls Savings Audit (`fix/gacha-modal-and-savings-audit`):**
  - **Pity Rules Modal Migration (`GachaPityTooltip.vue`, `AkModal.vue`):**
    - Diagnosed clipping issue on `/gacha`: when clicking the `(?)` question mark button in `AkPageHeader`, the inline popover was clipped by `.ak-page-header`'s `overflow: hidden;`, causing the dialog content to fall under lower page blocks as a cut-off border sliver.
    - Migrated `GachaPityTooltip.vue` to use standard `AkModal` (`teleport: true`), rendering cleanly into document body with backdrop, focus trap, Escape dismissal, and tactical Arknights theme (`GACHA // RULES & RATES`).
  - **Banner Forecast Dropdown Labels & Savings Audit (`GachaCalculator.vue`, `forecast.ts`, `en.json`):**
    - Audited pull accumulation calculations for both F2P and Monthly Card modes:
      - Confirmed Monthly Card is calculated as `F2P + Monthly Card`: F2P base (1800 Annihilation + 700 Dailies + 500 Weeklies = 3,000 Orundum/week = 5 pulls/week) + Monthly Card bonus (200/day * 7 = 1,400 Orundum/week) = 4,400 Orundum/week (7.33 pulls/week).
      - Confirmed calculation to banner start vs banner end:
        - Target `start`: computes savings until `bannerStartDate`. If the banner is already active, `daysUntil = 0` and badge displays `BANNER IS ACTIVE`.
        - Target `end`: computes savings until `bannerEndDate`, giving full savings available before the banner disappears.
    - Fixed dropdown label in `GachaCalculator.vue` so upcoming banners display `(Upcoming)` rather than confusingly repeating `(Banner Start)`.
  - **Tests & Quality Gates:**
    - Updated unit test `tests/unit/components/gacha/GachaPityTooltip.test.ts` to verify modal rendering, section contents, close button, and escape key listener.
    - Added E2E test in `tests/e2e/gacha.spec.ts` verifying clicking `(?)` in the header opens the `AkModal` dialog cleanly without clipping and closes on close button.
    - Passed all quality gates: `lint`, `typecheck`, `test` (118 files, 995 tests), `build` (Nuxt 4 + Nitro), and Playwright E2E.

- **Task 43 — Cloud Sync Auto-pull and Instant Hydration on Login (`fix/cloud-sync-auto-pull-on-login`):**
  - **Postgres Timestamptz & Timezone Offset Support in Zod Schema (`shared/schemas/userData.ts`):**
    - Diagnosed critical bug blocking cloud pulls: `z.string().datetime()` strictly requires UTC timestamps ending in `Z`. Supabase PostgreSQL returns `timestamptz` formatted with timezone offsets and microseconds (e.g. `2026-10-25T07:26:58.577316+00:00` or space-separated `2026-10-25 07:26:56.35+00`). Every single pull failed Zod validation with `Invalid ISO datetime`, causing `UserDataRowSchema.safeParse` to fail and data to be discarded silently.
    - Replaced strict `datetime()` with `TimestampSchema` (`z.string().refine((val) => !isNaN(Date.parse(val)))`) for both `updated_at` and `roster_synced_at`.
  - **False Conflict Resolution on Fresh/Mobile Devices (`app/utils/cloudSync/applyToStores.ts`):**
    - Removed `hasCustomSettings` from `hasLocalData()`. Previously, if a fresh device had local settings (such as default drop server or sanity preference), `hasLocalData` returned `true` even with 0 plans and 0 items, falsely treating an empty device as having conflicting data and blocking automatic pull into local stores.
  - **Instant Cloud Sync on Authentication (`useProfile.ts`, `SyncAccountModal.vue`, `useCloudSync.ts`):**
    - Integrated `cloudSync.syncUserData()` directly into `handleAuthSubmit()` in `SyncAccountModal.vue`. As soon as a user logs in (or registers and confirms session), the cloud data is immediately pulled and applied to local stores without requiring a page reload or clicking extra sync buttons.
    - Synchronized `user.value` immediately upon `signInWithPassword` in `useProfile.ts` so authentication state is instantly available.
    - Made `mockMaybeSingle` and `fetchProfile()` resilient against undefined query responses.
  - **Immediate Cloud Push upon Yostar Roster Sync (`SyncAccountModal.vue`):**
    - Added immediate `cloudSync.push()` upon completion of `applyYostarSync()`, ensuring newly synced depot inventory and roster are sent to Supabase cloud straight away without waiting for layout debounces.
  - **Tests & Quality Gates:**
    - Added unit tests in `tests/unit/shared/schemas/userData.test.ts` verifying Postgres offset timestamptz strings.
    - Added unit tests in `tests/unit/composables/useCloudSync.test.ts` verifying automatic application to empty devices and conflict detection when local data exists.
    - Added unit test in `tests/unit/components/sync/SyncAccountModal.test.ts` verifying instant cloud sync on login and push on Yostar sync.
    - All 118 test files (995 unit tests), `lint`, `typecheck`, `build` and Playwright E2E passed.

- **Task 42 — Account Headhunting Permits Mapping and Gacha Calculator Sync (`fix/gacha-account-permits`):**
  - **Account Sync Headhunting Permits & Recruitment Licenses (`shared/utils/yostar/index.ts`):**
    - Diagnosed missing Single and Ten-roll Permits from Yostar account synchronization: in the Arknights `/account/syncData` API payload, permits and licenses are placed inside `user.status` rather than `user.inventory` (`status.gachaTicket` for Single Permits, `status.tenGachaTicket` for Ten-roll Permits, and `status.recruitLicense` for Recruitment Licenses).
    - Updated `RawStatusSchema` in `shared/utils/yostar/index.ts` to include `gachaTicket`, `tenGachaTicket`, and `recruitLicense`.
    - Mapped these fields directly to depot item IDs `'7003'` (Headhunting Permit), `'7004'` (Ten-roll Headhunting Permit), and `'7001'` (Recruitment Permit) in `mapYostarSync()`.
  - **Depot Currencies Top Bar (`app/pages/depot.vue`):**
    - Added Headhunting Permits (`7003`) and Ten-roll Permits (`7004`) to `CURRENCY_IDS` (preventing duplication in the lower materials grid) and rendered dedicated steppers with `AkItemIcon` in the top currencies bar (`.ak-depot__currencies`).
  - **Gacha Calculator Treasury Synchronization (`app/components/gacha/GachaCalculator.vue`):**
    - Ensured `GachaCalculator.vue` automatically pre-fills treasury inputs (`permitsSingle`, `permitsTen`, `orundum`, `originitePrime`) on mount and reacts smoothly to `depotStore` updates via `watch` and `fillFromDepot()`.
  - **Tests & Quality Gates:**
    - Added unit test in `tests/unit/shared/yostar/mapSyncData.test.ts` verifying extraction of status-level `gachaTicket`, `tenGachaTicket`, and `recruitLicense` into depot items.
    - Updated E2E suite `tests/e2e/depot.spec.ts` to verify Single and Ten-roll permits present in the depot currency bar.
    - Added E2E test in `tests/e2e/gacha.spec.ts` verifying end-to-end user flow: setting permits in depot and navigating to `/gacha` automatically pre-fills calculator inputs and recalculates available pulls (including 26 pulls from 1200 orundum + 4 singles + 2 ten-rolls).
    - Quality gates passed: `lint`, `typecheck`, `test` (118 files, 989 tests), `build` (Nuxt 4 + Nitro), Playwright E2E.

- **Task 41 — Wave 4: PWA E2E coverage, Yostar UI session audit & Global Supabase Cloud Sync (`test/wave-4-pwa-yostar-audit`):**
  - **Global Supabase Cloud Sync Persistence (`default.vue`, `useCloudSync.ts`, `settings.vue`):**
    - Diagnosed and fixed Supabase cloud sync data persistence across routes and devices: previous auto-sync was scoped only to `settings.vue` and was terminated on route unmount, preventing plans, depot items, and settings modifications made on `/planner`, `/depot`, or `/farming` from ever syncing to Supabase.
    - Moved auto-sync watcher to `app/layouts/default.vue` at the root layout level, tracking plans, depot items, currencies, and settings with a 2000ms debounce across all pages.
    - Updated `useCloudSync.ts` to use shared `useState` across Nuxt context for `pulling`, `pushing`, `lastSyncedAt`, `error`, and `hasPendingChanges`.
    - Added automatic cloud sync pull on initial app load for existing authenticated sessions (`onMounted`), intelligent conflict auto-resolution when local and cloud datasets are identical, and an `isApplyingCloudData` guard to prevent circular echo pushes.
  - **PWA Installation & Standalone Detection E2E (`AkInstallApp.vue`, `tests/e2e/pwa.spec.ts`):**
    - Extended `AkInstallApp.vue` to listen directly to native `beforeinstallprompt` browser events with prompt execution and post-install state cleanup (`installed` ref).
    - Created automated Playwright test suite in `tests/e2e/pwa.spec.ts` testing:
      1. Triggering `beforeinstallprompt`, verifying `.ak-install-app__button` appearance, clicking "Install app", and asserting prompt invocation.
      2. Standalone display-mode hiding both the install button and hints.
      3. iOS Safari user-agent detection displaying the manual "Share -> Add to Home Screen" instruction hint.
      4. Standalone iOS web app suppressing the instruction hint.
  - **Yostar UI Session Persistence & Disconnect E2E (`tests/e2e/yostar-ui.spec.ts`):**
    - Created automated Playwright test suite in `tests/e2e/yostar-ui.spec.ts` verifying:
      1. Session token storage in `localStorage['arkcalc_yostar_session']` upon successful login.
      2. Reloading with valid session restoring the `SAVED SESSION` state without prompting for email/code.
      3. Clicking `DISCONNECT` (`.sync-modal__disconnect-btn`) clearing `localStorage` and restoring the login form.
      4. Automatic cleanup of expired session tokens on app startup with graceful fallback to login form.
  - **Known Issues Audit (`docs/known-issues.md`):**
    - Closed issues #4 (Yostar UI session verification) and #54 (PWA beforeinstallprompt automation) as `Resolved`.
    - Updated deferred architectural items (#6, #8, #28, #29, #51, #57, #58, #59) to `Deferred`.
  - **Quality Gates:**
    - Passed all linters, type checks, unit tests, and Playwright E2E suites.

- **Task 40 — Operator Talents Progression Grouping & Gacha Pulls Forecast to Banner Start (`fix/talents-progression-gacha-start-forecast`):**
  - **Operator Talents Grouping (`AkOperatorTalentsPanel.vue`):**
    - Grouped operator talents by title into a single card per talent with an index badge (`TALENT 1`, `TALENT 2`, etc.), preventing duplicated talent headers (such as 4 duplicate "Floating Above the Earth" headers on Angelina the Dream Deliverer).
    - Rendered progression stages (Elite phase, level, potential requirements, and `AkRichText` descriptions) cleanly inside `.ak-operator-talents-panel__progression-list`.
  - **Gacha Pulls Savings Forecast to Banner Start (`forecast.ts`, `gacha.vue`, `GachaCalculator.vue`):**
    - Added support for forecasting pulls until either banner start date or banner end date (`target: 'start' | 'end'`, defaulting to `'start'`).
    - Extended `ForecastInput` and `ForecastResult` with `bannerStartDate`, `bannerEndDate`, `target`, and `isAlreadyStarted`.
    - Added `resolveBannerStartDate(banner)` in `gacha.vue` resolving `globalStartDate`, `openIso`, `openTime`, `getEstimatedGlobalDate`, and `cnStartDate`.
    - Added interactive target toggle in `GachaCalculator.vue` (`Calculate Until: [Banner Start] / [Banner End]`, default `'start'`), updating summary copy (`Pulls by start` / `Pulls by end`), remaining days badge, and dynamic subtitle.
  - **Tests & Quality Gates:**
    - Unit tests in `AkOperatorTalentsPanel.test.ts` for talent grouping and stage progression rendering.
    - Unit tests in `forecast.test.ts` and `GachaCalculator.test.ts` for start vs end target date calculations and toggle reactivity.
    - E2E tests in `operator-detail.spec.ts` for talent progression grouping and `gacha.spec.ts` for banner start / end forecast toggle.
    - Quality gates passed: `i18n:check` (784 keys), `lint`, `typecheck`, `test` (118 files, 988 tests), `build` (Nuxt 4 + Nitro).

- **Task 39 — Wave 3: Mobile UX art viewer & farming layout reorder (`fix/wave-3-mobile-ux`):**
  - **Operator Art Viewer (`AkArtViewer.vue`):**
    - Unified responsive mobile breakpoint to `@media (width <= 768px)`.
    - Handled background closing on mobile/desktop via canvas tap outside the artwork bounds (using `getBoundingClientRect()`), ignoring click events during or immediately after active drag/pan gestures (`hasDragged` flag).
    - Enabled smooth multi-touch gestures (pinch-to-zoom and pan) with seamless recovery back to 1-finger pan if 1 finger lifts.
    - Constrained artwork scaling using `max-width: 100%; max-height: 100%; width: auto; height: auto; object-fit: contain;` without clipping or horizontal overflow across portrait and landscape orientations (`touch-action: none; overscroll-behavior: contain; overflow: hidden;`).
    - Compacted controls, navigation arrows, and thumbnail buttons on screens `<= 768px`.
  - **Farming Layout Reordering (`farming.vue`):**
    - On mobile screens (`@media (width <= 768px)`), Total Cost (`.farming-page__cost-card`) renders first (`order: 1`), followed by Suggested Farming Stages (`.farming-page__stages-card`, `order: 2`), Material Breakdown (`order: 3`), and Supply Schedule (`order: 4`).
    - On desktop (`> 768px`), layout remains standard (Stages on the left, Total Cost on the right).
  - **Tests & Quality Gates:**
    - Unit tests in `AkArtViewer.test.ts` for backdrop tap close, bounds detection, drag-suppressed close, and multi-touch pinch zoom.
    - E2E tests in `operator-detail.spec.ts` for 375px mobile viewport full-screen art scaling, body scroll lock, and outside tap close.
    - E2E tests in `farming.spec.ts` for mobile vertical order (`costBox.y < stagesBox.y`) and desktop column order (`stagesBox.x < costBox.x`).
    - Quality gates passed: `lint`, `typecheck`, `test` (118 files, 983 tests), `build` (Nuxt + Nitro).

- **Task 32 — Domain migration to `rhodeslab.vercel.app` (`chore/domain-rhodeslab`):**
  - Updated `site.url`, `i18n.baseUrl`, schema.org operator URLs and the E2E allow-list from
    `arkcalc.vercel.app` to `rhodeslab.vercel.app`.
  - Vercel: new domain attached and primary; `arkcalc.vercel.app` now 308-redirects to it.
  - Supabase Auth `site_url` and `uri_allow_list` updated to the new origin; email
    confirmation remains disabled.
  - Remaining manual: Google Search Console change-of-address/sitemap and a final PWA
    installability check on the new deployment.

- **Task 31 — RhodesLab rebrand, logo and PWA (`feat/rhodeslab-pwa`):**
  - Renamed user-facing brand to **RhodesLab**: header wordmark, page titles, dashboard copy,
    UI/gacha watermarks, README/NOTICE, `site.name`, package name and backup filename.
  - New cut-corner **R** mark: `public/logo.svg`, transparent `public/logo-mark.svg`,
    favicon and PWA icons (192/512/maskable/Apple touch).
  - Added `@vite-pwa/nuxt`: manifest, auto-update service worker, installability head tags
    and an **Install app** footer button with an iOS Share hint.
  - Preserved `arkcalc_*` storage keys and the `arkcalcVersion` export field for data
    compatibility. Domain migration is documented in `docs/rebrand.md` and remains manual.
  - Chrome CDP `Page.getInstallabilityErrors` empty on the production build; service worker
    activated; manifest and icons return 200.

- **Task 26 — Yostar account sync (`feat/yostar-sync`):**
  - **Goal:** replace the Yostar tab stub (a flag flip and a modal close) with a real
    e-mail-code login that imports the Global account roster and depot, with honest
    loading/error/empty states and an unofficial-integration advisory.
  - **Endpoints verified live 2026-10-21** (Node 22 `fetch`, full table in
    `docs/yostar-sync.md`): `ak-conf.arknights.global` network config gives
    `gs https://gs.arknights.global:8443` and `u8/as https://as.arknights.global`; the
    account SDK is **not** on `as` (404 there) but on
    `https://en-sdk-api.yostarplat.com` (`/yostar/send-code`, `/yostar/get-auth`,
    `/user/login`); client version from
    `ark-us-static-online.yo-star.com/.../Android/version`; `account/login` and
    `account/syncData` on `gs` (`syncData` without a secret -> `code 5574`). Same flow as
    `thesadru/ArkPRTS` (`arkprts/auth.py`) and `neeia/ak-roster` (`yostarAuth.ts`).
    Deliberately invalid inputs were used (`not-an-email`, bogus code/token): the SDK
    answered `100400` / `100303` / `100190`. No real e-mail or code was involved.
  - **Stateless proxy (`server/utils/yostar.ts`, `server/api/yostar/*`):** the e-mail,
    the code, the u8 token and the session secret are locals of one request; nothing is
    cached, persisted or logged, every route sets `cache-control: no-store`, errors carry a
    reason enum only (never an upstream message, e-mail or token), and the sync payload has
    no account identifiers. Timeouts: 8 s per upstream request -> `504`.
  - **On-device token (owner decision 2026-10-21):** `/api/yostar/login` also returns
    `session { uid, token, expiresAt }`; the client keeps it in
    `localStorage['arkcalc_yostar_session']` (not sessionStorage, not Supabase, never on the
    server) with a 30-day cap, since Yostar publishes no expiry. `/api/yostar/sync` takes
    that pair and re-walks u8 -> account/login -> syncData (five calls, no code). A rejected
    token maps to `401 invalid_session`: the entry is deleted and the UI asks for a new code.
    The tab shows a `SAVED SESSION` panel with the expiry, `SYNC NOW` and `DISCONNECT`, and
    warns that the token lives in this browser. `AGENTS.md` §4 records the exception.
  - **Mapping (`shared/utils/yostar`):** `user.troop.chars` -> operators (`elite`,
    `level`, `mainSkillLvl`, mastery per unlocked skill, module stages, potential,
    trust), `user.inventory` -> depot items (currency pseudo-items `4001`/`4002`/`4003`
    excluded), `user.status` -> doctor name/level plus LMD, Orundum and
    `payDiamond + freeDiamond`. Unknown operator/item ids are skipped and reported,
    malformed entries are counted, and no input can make the mapper throw.
  - **Client:** `useYostarSync` (send code, login, re-sync, token storage/expiry, reason
    mapping), a persisted roster store (`arkcalc_roster`, gameplay state only) and
    `depotStore.importSnapshot`. The modal renders the region selector (only EN enabled),
    the code button with sending/sent states, a translated error alert, a success summary
    with skipped-id counts, an empty state and the ToS advisory; nothing is written until
    the proxy returns a valid payload, and a previous result is cleared when the modal
    reopens. Flag: `runtimeConfig.public.yostarSyncEnabled`
    (`NUXT_PUBLIC_YOSTAR_SYNC_ENABLED=false` hides the tab and 404s all three routes).
  - **Supabase registration copy:** with `mailer_autoconfirm=true` a successful sign-up
    ships a session, so the tab now says `Account created and signed in.` and only falls
    back to `Registration completed. Check email...` when no session was created. The
    success alert moved out of the unauthenticated branch, otherwise it disappeared the
    moment the view switched to the authenticated card.
  - **Notable fix outside the module:** adding three H3 routes pushed Nitro's typed-route
    union past TypeScript's instantiation depth (`TS2321`) in `useOperatorDetail`,
    `useOperatorSkins`, `useOperatorHandbook` and `useGachaPageData`. Runtime-built URLs
    now go through `app/utils/fetchJson.ts` (same `$fetch` runtime, no route-literal
    matching). Without it `npm run typecheck` fails; verified by removing the routes and
    by reverting the fix.
  - **Tests:** 84 new unit tests — mapper 7, transport chain 20 (fake `fetch`: chain
    order, wrong code, 429, timeout, missing token, no console output, credentials absent
    from URLs and errors, token re-sync, `invalid_session`, TTL), routes 16 across the
    three routes, composable 18 (token storage, expiry, malformed entry, 401 clears,
    disconnect), modal 21, stores 13 — plus `tests/e2e/sync-modal.spec.ts` (5 cases against
    the production preview: login, saved-session re-sync, 401 clears the token, 360 px and
    1280 px, no console errors; every `/api/yostar/*` call intercepted).
  - **Gates (2026-10-21):** `lint` clean, `typecheck` clean, `test` 911 / 108 files,
    `data:validate` 0 issues, `i18n:check` 715 keys, `build` (`NUXT_BUILD_DIR=.nuxt-agent`)
    clean. Client bundle unchanged: `_nuxt` 3.54 MB / 79 files, JS 2.85 MB / 50 files
    (baseline 3.53 MB / 79 and 2.85 MB / 50); the `/api/yostar/login` route chunk is 187 KB
    because it bundles the item and operator catalog server-side.
  - **Live verification (2026-10-21):** `POST /api/yostar/login` with the owner's code
    returned 200: 132 operators, 78 depot items, doctor level 72. `POST /api/yostar/sync`
    with the returned session (no code) returned the same counts. A **malformed** saved
    token returned `502 unavailable`, not `401 invalid_session`; the client's 401-clears
    path remains covered by unit/e2e mocks, and the corrupted-token case is recorded in
    `docs/known-issues.md`. UI reload/SAVED SESSION/DISCONNECT were not exercised live.
  - **Deferred:** JP/KR realms, exact Yostar error-code coverage, Amiya `tmpl` variants,
    the Vercel 10 s function budget versus the seven-call chain, the accepted XSS exposure
    of the `localStorage` token and the missing upstream expiry — all recorded in
    `docs/known-issues.md`.

- **Task 29 — Licenses, attribution and reuse terms (`docs/licenses`):**
  - Added root `NOTICE` and `docs/licenses.md` with a component-by-component breakdown:
    code (MIT), wiki-derived data (CC-BY-SA 4.0), game IP/game data (Hypergryph/Yostar,
    not relicensed), fexli art source (no upstream license, attribution only), Penguin
    Statistics drop data (CC BY-NC 4.0), optimized WebP assets, and third-party npm
    packages.
  - Updated `README.md`, the in-app footer attribution string (no key changes) and
    `docs/assets.md` to link the notice and name the actual data sources; added change
    notes for CC-BY-SA attribution.
  - No application code or data changes; `i18n:check` key count unchanged.

- **Task 28 — Slow 4G performance: honest metrics and server-side datasets (`perf/slow-internet`):**
  - **Goal & context:** Task 27 removed the per-operator chunk explosion, but `tests/e2e/throttling.spec.ts` reported `LCP/TBT = 0` (no PerformanceObserver) and only asserted `scriptKb > 0`; `docs/metrics-operators.json` from 2026-10-17 was stale. Task 28 makes the suite measure real Core Web Vitals, stores per-page medians, enforces budgets, and moves the two heaviest client datasets behind Nitro.
  - **Honest metrics harness (`tests/e2e/throttling.spec.ts`):**
    - Slow 4G via CDP (`1.6 Mbps` down / `750 Kbps` up, `150 ms` latency), `4x` CPU throttling, `360×640`, three runs per page in a fresh browser context (no shared HTTP cache).
    - `PerformanceObserver` with `buffered: true` for `largest-contentful-paint`, `layout-shift` (CLS without recent input), `longtask` (TBT = Σ duration − 50 ms) and `paint` (FCP). Script bytes come from `response.body()` of every script response; transfer bytes from `performance.getEntriesByType('resource')`; TTFB/nav from the navigation entry.
    - Pages: `/`, `/operators`, `/operators/char_172_svrash`, `/gacha`, `/depot`, `/farming`. The test writes `docs/metrics-operators.json` (timestamp, network, CPU, runs, per-page medians + raw runs) and asserts `scriptKb`, `LCP > 0` and per-page budgets.
  - **Datasets moved out of the client bundle:**
    - `data/skins.json` (1.62 MB file, 1255 KB compiled chunk) was a template dynamic import on every operator detail page. It is now a Nitro server asset (`assets:skins`) read once and grouped by `charId` (`shared/utils/skin.ts#groupSkinsByCharId`); `/api/skins/[id]` returns only that operator's outfits (SilverAsh: **5.7 KB** vs 1.8 MB server file). `useOperatorSkins` keeps its `useAsyncData` contract and uses `useRequestFetch()` on SSR.
    - `data/banners.json` (2.08 MB file, 1364 KB compiled chunk) was imported by `/gacha`. `/api/gacha/banners` returns a compact projection (`shared/utils/gachaPageData.ts`): current EN banner with its rate-up roster, the 11 upcoming CN banners and the Global lag. Payload: **10.2 KB** vs 1.48 MB JSON. Filters, calculator, EST dates and the empty/error/loading states are unchanged; the page now uses `useGachaPageData` (`useRequestFetch` + `$fetch`).
    - No data, schemas or `data:validate` input changed; nothing was copied to `public/`; no dependencies were added.
  - **Bundle effect (production build, `NUXT_BUILD_DIR=.nuxt-agent`):**
    - `.output/public/_nuxt`: **6.07 MB / 80 files → 3.53 MB / 79 files**; JS **5.38 MB / 51 → 2.85 MB / 50**.
    - Largest remaining client chunks: penguin + stages **1371 KB** (`/farming`, deferred), route map 402 KB, items 207 KB, operators index 147 KB.
    - Server assets added: `chunks/raw/banners.mjs` (2348 KB) and `chunks/raw/skins.mjs` (1812 KB), server-only. Server chunks **153 → 156**.
    - Build: 1m 23s baseline worktree → **1m 15s**.
  - **Slow 4G medians (3 runs, 2026-10-21; baseline 13:41, after 14:07):**

    | Page                         | scriptKb before → after | transferKb before → after | LCP ms before → after | TBT ms before → after | CLS before → after | nav ms before → after |
    | :--------------------------- | ----------------------: | ------------------------: | --------------------: | --------------------: | -----------------: | --------------------: |
    | `/`                          |         1197 → **1197** |               1442 → 1442 |           1288 → 1460 |             200 → 611 |      0.024 → 0.024 |           8108 → 8172 |
    | `/operators`                 |           960 → **897** |               1820 → 1757 |           2016 → 2240 |             545 → 744 |      0.002 → 0.002 |         10055 → 10456 |
    | `/operators/char_172_svrash` |         1370 → **1223** |               3674 → 2207 |           8344 → 8388 |             483 → 740 |              0 → 0 |         13704 → 12350 |
    | `/gacha`                     |         2572 → **1072** |               3351 → 1834 |           2360 → 2728 |            388 → 1268 |      0.001 → 0.001 |         13032 → 11754 |
    | `/depot`                     |         1068 → **1061** |               2387 → 2380 |           1784 → 2000 |            664 → 1728 |      0.177 → 0.177 |         13496 → 13806 |
    | `/farming`                   |         2645 → **2432** |               3175 → 2883 |           1636 → 1884 |             327 → 690 |      0.004 → 0.004 |           9642 → 9989 |
    - **`/gacha` (the targeted dataset): script −58.3%, transfer −45.3%, nav −9.8%.** Detail: transfer **−39.9%** (the 1255 KB skins chunk no longer downloads; `scriptKb` under-counted that chunk in the old run because its response body was not readable), nav −9.9%.
    - LCP/TBT/CLS runs on this Windows host are noisy. A paired baseline re-measure at 13:56 (baseline worktree, same host) gave `/gacha` LCP 2632 ms, `/depot` 2004 ms, `/farming` 1892 ms, i.e. untouched pages are flat (depot −0.2%, farming −0.4%) and gacha LCP moves within +3.6%. LCP **did not drop by 20%**: FCP = LCP on these pages and happens before hydration, so they are bound by SSR HTML (331 KB) + render-blocking CSS at 1.6 Mbps, not by the removed data chunk. Recorded in `docs/known-issues.md` with the exact reason; no numbers were massaged.
    - Budgets (median of 3 runs + ~20% headroom, calibrated on the CI Ubuntu run): `/` 1450 KB / 1800 ms, `/operators` 1500 / 2600, detail 1650 / 11500, `/gacha` 1600 / 4000, `/depot` 1300 / 2800, `/farming` 3200 / 2600. CI counts the shared route-map chunk more consistently than the local host (e.g. `/operators` median 1255 KB there vs 897 KB here), so the budgets use the higher CI numbers.

  - **Production preview fix:** `nuxt.config.ts` now sets `nitro.externals.inline: ['pinia']`. Previously `@pinia/nuxt` inlined Pinia into the server entry while page chunks imported the external package, so `getActivePinia()` failed on Windows and 4 of the 6 measured pages returned 500. All six pages and both new APIs now return 200 on `node .output/server/index.mjs`.
  - **Tests & gates:** unit suite **817 tests / 102 files** pass (was 802/99): new `groupSkinsByCharId` real-data coverage, `fetchOperatorSkins`/`useOperatorSkins` (endpoint, unsafe ids, error fallback), `buildGachaPageData` (real dataset projection, size <5% of dataset, runtime guard), `fetchGachaPageData`, updated page test with the projection contract. `lint`, `typecheck`, `data:validate` (861 banners), `i18n:check`, `build` clean. Playwright: throttling suite green against the production build; operator-detail e2e adds a skins endpoint check.
  - **Deferred:** farming matrices (1.37 MB penguin + stages) and `items.json` (207 KB via `AkItemIcon`) remain in the client; LCP target not reached (SSR-bound); `scriptKb` body-count variance ±150–400 KB — see `docs/known-issues.md`.

- **Server Data Assets: operator detail & handbook (`refactor/server-data-assets`):**
  - **Context & Motivation:**
    - `useOperatorDetail` / `useOperatorHandbook` loaded one JSON per operator via template-literal dynamic imports. Vite/Nitro emitted one chunk per file: **1005 `.output/server/chunks`** and **920 client JS chunks**, pushing builds to OOM at ~2040 MB.
    - `NODE_OPTIONS=--max-old-space-size=4096` and `sourcemap: false` only masked the chunk explosion.
  - **Approach (see `docs/server-data-assets.md`):**
    - Raw `nitro.serverAssets` over `data/operators` + `data/handbook` was rejected: Nitro 2.13.4 bundles each server asset as its own `import('raw:…')` chunk. A 3-file probe produced exactly 3 chunks (`chunks/raw/*.mjs`), i.e. it would recreate the 866 chunks.
    - Implemented build-time aggregation into **8 operator + 4 handbook bucket files** (`modules/server-data-assets/`), exposed as `serverAssets` (`assets:operators`, `assets:handbook`). Generated output lives in `<rootDir>/.cache/server-data-assets` because Nuxt clears the build directory after `nitro:config` (a buildDir-based first version silently lost the assets; caught by production verification).
    - Added `server/api/operators/[id].get.ts` and `server/api/handbook/[id].get.ts`: id validation `^[a-zA-Z0-9_]+$` (400 for malformed/traversal), 404 for unknown or broken data, `cache-control: public, max-age=3600`.
    - Bucket mapping is a deterministic FNV-1a hash (`shared/utils/operatorData.ts`), so no id→bucket manifest is needed. `server/utils/operatorData.ts` caches parsed buckets in-process (bounded by the 12 buckets).
    - Composables keep their public contract (`useAsyncData` keys, `default: null`, id `watch`, handbook Map cache with object identity, null for Amiya patch forms). SSR uses `useRequestFetch()` (internal request, no absolute origin), client navigation uses `$fetch`; helpers accept an injectable fetcher for tests. Planner store keeps its client-only `$fetch` path.
    - `data/**`, schemas and `data:validate` untouched; no new dependencies; no data copied to `public/`.
  - **Measured (production build, `NUXT_BUILD_DIR=.nuxt-agent`, local Windows, before → after):**
    - `.output/server/chunks`: **1005 → 153** (12 of them are the data buckets).
    - `.output/server`: **50.68 MB → 38.65 MB**; `.output/public/_nuxt`: **28.96 MB / 920 JS → 6.07 MB / 51 JS**; `.output` excluding the local-only `public/art` mirror: **80.50 MB → 45.56 MB** (−43%).
    - Build: **1m 20s → 1m 14s cold / 0m 50s warm**; peak process-tree working set **4.1 GB → 2.6 GB**.
    - Nitro server total reported size: **40.5 MB (8.59 MB gzip)**.
  - **Tests & Gates:**
    - Full suite: **802 tests / 99 files**, 0 failed, 0 skipped (was 789 / 96). New: bucket generator (grouping, cache invalidation, stale-file cleanup, all real operator/handbook ids), id validation, `useOperatorDetail` (previously untested), rewritten `useOperatorHandbook` (real data via fs, cache identity, 404/patch forms, invalid ids); planner/farming/dossier/info-panel tests inject the fs-backed API double.
    - `lint` 0 errors, `typecheck` 0 errors, `data:validate` 0 integrity issues (432 handbooks, 861 banners), `i18n:check` 689 keys.
    - Playwright on 3001: `/operators/char_002_amiya?tab=info` contains dossier fields in SSR HTML, patch section present; `/operators/char_285_medic2` has no patch section; `/operators/char_1001_amiya2` renders no dossier; invalid id renders the tactical 404; client-side navigation hits `/api/operators/…` + `/api/handbook/…` (200); 0 console errors; `scrollWidth == clientWidth` at 360 and 1280.
    - Production server: `/api/operators/char_002_amiya` 200, `/api/handbook/char_002_amiya` 200, `/api/handbook/char_1001_amiya2` 404, operator SSR HTML contains dossier data.
  - **Deferred:** local Windows production preview returns 500 for store-backed pages (`/`, `/gacha`, …) with `getActivePinia()`; reproduced on unmodified `main`, pre-existing and environment-specific (CI Ubuntu and Vercel are green). Recorded in `docs/known-issues.md`. Dev server must be restarted after `npm run data:*` to pick up regenerated buckets (cache signature is checked at startup).

- **Current EN Banner as a Banner Card (`feat/gacha-current-card`):**
  - **Context & Motivation:**
    - The active Global banner on `/gacha` was a bespoke hero (`.gacha-current-en`): title, "Ends: Oct 28", 6 rate-up operators, no banner art, and a different visual format from the cards below.
    - The owner asked for the active EN banner to look like the list card (`GachaBannerCard`); `LIMITED_EN_42_0_1` already has published art from Task 24, and the full banner (rate-up composition, EN dates) lives in `banners`, not in `meta.currentEnBanner`.
  - **Implementation Details:**
    - **Page (`app/pages/gacha.vue`):** the custom hero markup and its CSS (~155 lines: `__body`, `__main`, `__meta-bar`, `__title`, `__end-wrap`, `--selected`, `--empty`) are removed. The section now renders a small header (`PRTS // GLOBAL ACTIVE HEADHUNTING` + `GLOBAL // EN`) above `<GachaBannerCard :banner="currentEnFullBanner" :is-selected="activeBanner?.id === currentEnFullBanner.id" @select="selectBanner" />`. No extra `role="button"`/click wrapper, no `globalEstimate`/`isNext`. Title, dates and `ACTIVE NOW` are not duplicated outside the card. Default `activeBanner` still resolves to the current EN banner.
    - **Card (`app/components/gacha/GachaBannerCard.vue`):** the art URL is the published `artId` file. `resolveAsset('banner', …)` still strips the legacy `_EN` suffix first, so the card now puts `${OPTIMIZED_ASSETS_CDN}/banners/${artId}.webp` first and keeps the other candidates after it. Verified by HEAD requests: `banners/LIMITED_42_0_1.webp` → **404**, `banners/LIMITED_EN_42_0_1.webp` → **200** (40,572 bytes). No new component, no new prop, no duplicated rate-up rendering (`GachaRateUpOps` is still reused).
    - **i18n:** added `gacha.currentBanner.server` = `GLOBAL // EN`; the previous hardcoded label is now a translation key. `i18n:check`: **689** keys (was 688).
  - **Tests:**
    - `tests/unit/pages/gacha.test.ts` (11 tests): the hero test now finds `GachaBannerCard` inside `.gacha-current-en`, asserts the header labels, title `Sealed With Time`, `<img class="gacha-banner__art-img">` with `src` = `LIMITED_EN_42_0_1.webp` and `width="480"`, 6 rate-up avatars, `SECONDARY RATE-UP` / `5★ OPERATORS`, `EN: Oct 14, 2026 – Oct 28, 2026`, `endIso` = `2026-10-28T10:59:59.000Z`, `ruleType` = `LIMITED` (+ `gacha-banner--limited` / `--active` / `--selected` classes) and `ACTIVE NOW`.
    - All card-count and filter assertions are scoped to `.gacha-page__upcoming` (11 upcoming, 7 standard / 4 limited / 0 joint), and the hero card is asserted not to leak into that section.
    - `tests/unit/components/gacha/GachaBannerCard.test.ts`: 18 → 19 tests, previous checks untouched; new test asserts the published `LIMITED_EN_42_0_1.webp` is preferred over the legacy stripped `LIMITED_42_0_1.webp`.
    - Full suite: **789 tests / 96 files**, 0 failed, 0 skipped, 0 todo (was 788).
  - **Quality Gates & Metrics:**
    - `lint`: 0 errors, 0 warnings (ESLint + Stylelint); `typecheck`: 0 errors; `data:validate`: 0 integrity issues (861 banners checked); `i18n:check`: 689 keys.
    - `build` (`NUXT_BUILD_DIR=.nuxt-agent`): 53.1 MB (10.4 MB gzip) in 2m 08s.
    - Playwright (port 3001, dev:agent): hero card is `gacha-banner--limited gacha-banner--active gacha-banner--selected`; art natural size **480×262**, rendered 338×149 at 1280, 298×149 at 360; 6 rate-up avatars; `EN: Oct 14, 2026 – Oct 28, 2026`; `ACTIVE NOW`; 11 upcoming cards; `scrollWidth == clientWidth` at 360, 768, 1280 and 1920; console 0 errors / 0 warnings; hero art response **200**. Clicking the first upcoming card's badge bar moves selection (hero `aria-pressed` false, calculator targets change) and clicking the hero restores it.
    - Screenshots: `docs/screenshots/task25-gacha-hero-1280.png`, `docs/screenshots/task25-gacha-hero-360.png` (gitignored).

- **Banner Art: Visible Window, EN Pair Mapping & Wiki Source (`fix/banner-art`):**
  - **Context & Motivation:**
    - 335 of 861 banners had art (304 CN + 31 EN). The current EN banner and 2 of the 11 upcoming cards (`SPECIAL_73_0_3`, `SPECIAL_77_0_4`) were placeholders.
    - 9 EN banners used art of a foreign CN banner because EN candidates were built by stripping `_EN` instead of following `pairedBannerId`.
  - **Implementation Details:**
    - **Art mapping (`shared/utils/gacha/index.ts`):**
      - `getBannerArtCandidates(id, server, pairedBannerId?)`: for an EN banner with a known pair the order is paired CN id → raw EN id; the stripped `_EN` id is not used, because a known pair proves it belongs to a different banner. Without a pair the old stripped → raw fallback stays.
      - `build-banners.ts` passes `pairedId` for EN banners; `build-banner-thumbs.ts` passes `pairedBannerId` and now merges the existing `data/banner-arts.json` instead of overwriting wiki-sourced ids.
    - **Wiki-sourced art (12 files):**
      - Parsed the exact `src` of 1024px thumbnails from `Headhunting/Banners/2026` (current EN) and `Headhunting/Banners/Upcoming` (11 CN), matched by `cnStartDate` and the Global date, verified the PNG signature and dimensions (all 1024px wide), then resized to 480px WebP (quality 80, effort 4).
      - Published 12 files in `Migetsu/arkcalc-assets` commit **`e5e06cebacf644b149ac1dfce6048b4c7fd5e899`** (9 CN replaced with wiki versions, 3 new: `SPECIAL_73_0_3`, `SPECIAL_77_0_4`, `LIMITED_EN_42_0_1`). Total 305,026 bytes (~298 KB), 20.1–39.6 KB per file.
      - Updated `OPTIMIZED_ASSETS_COMMIT`; `data/banner-arts.json` grew from 304 to 307 entries; `data/banners.json` rebuilt.
    - **Documentation:** wiki source, CC-BY-SA 4.0 attribution and pin workflow in `docs/assets.md`; pair-first mapping in `docs/data-banners.md`.
  - **Measured Data:**
    - `hasArt`: 335 → **454** (CN 304 → 306, EN 31 → 148).
    - Field diff: **121 added** (2 CN + 119 EN), **2 removed**, **7 changed** (the 7 fixed EN banners now point at their paired CN art).
    - The 2 EN banners whose paired CN pool has no art (`NORM_EN_30_0_3` → `CLASSIC_49_0_1`, `NORM_EN_32_0_4` → `CLASSIC_54_0_2`) now honestly have `hasArt: false` instead of foreign art.
    - Duplicate `artId` groups: 31 before → 145 after (123 legitimate CN↔EN pairs, 22 legacy non-pair groups).
    - Remaining without art: 147 CN and 260 EN (36 with a pair lacking art, 224 unpaired).
  - **Tests:**
    - `getBannerArtCandidates`: pair priority, no foreign stripped fallback, no-pair fallback, inferred server (+3 tests).
    - Committed-dataset test updated to 306 CN / 148 EN and extended with explicit pair-art assertions for the 7 fixed EN banners plus the 2 honest misses.
    - Full suite: **788 tests / 96 files**, 0 failed, 0 skipped.
  - **Quality Gates & Metrics:**
    - `data:validate`: 0 integrity issues.
    - `lint`: 0 errors, 0 warnings; `typecheck`: 0 errors; `i18n:check`: 688 keys.
    - `build`: 53.1 MB in 2m 14s (`NUXT_BUILD_DIR=.nuxt-agent`).
    - Playwright (port 3001): 11/11 cards have `<img class="gacha-banner__art-img">`, 480×154 each, 0 placeholders, 11/11 CDN responses **200**, no horizontal overflow at 360 and 1280 px. The hero still does not render art (Task 25).

- **Upcoming CN Banner Window & EST Global Forecast (`feat/gacha-upcoming-window`):**
  - **Context & Motivation:**
    - `/gacha` rendered the full 453-banner CN archive with "Show More / Show All" pagination, while the current Global hero showed only its title and end date.
    - Product decision (owner, 2026-10-20): show the current EN banner with its rate-up roster, and below it only the CN banners that have not reached Global yet and have a known rate-up composition.
  - **Implementation Details:**
    - **Window & forecast (`shared/utils/gacha/index.ts`):**
      - `parseBannerDate` parses `YYYY/MM/DD` and `YYYY/MM/DD HH:mm:ss` as UTC; `formatHumanDate` now uses it, so date-time values no longer depend on the host time zone.
      - `getUpcomingCutoff` = latest CN `openTime` that already has a valid `globalStartDate`; `getUpcomingBanners` keeps CN banners after the cutoff with no real Global date and a non-empty `rateUp6`/`rateUp5`, sorted oldest first. The clock is not used.
      - `getGlobalLagPairs` / `getGlobalLagDays` take the 12 most recent confirmed CN→Global pairs (sorted by CN start) and return the median lag.
      - `getEstimatedGlobalDate` = CN-local start (`cnStartDate`, fallback UTC+8 from `openTime`) + `round(lag)` days, returned as `YYYY-MM-DD`.
    - **Page (`app/pages/gacha.vue`):**
      - Hero keeps its layout and now renders the full banner's rate-up roster from `banners` (LIMITED_EN_42_0_1: 2×6★, 3 secondary 6★, 1×5★).
      - Section `CN // UPCOMING` / "Upcoming on Global" renders all 11 cards immediately; `PAGE_SIZE`, `visibleCount`, "Show More", "Show All" and the pagination markup were removed.
      - Type filters kept (7 standard / 4 limited / 0 joint_operation); an empty filter renders `AkEmptyState`.
      - First upcoming card gets `NEXT ON GLOBAL`; every card without a real Global date shows `≈ <date>` plus an `EST` badge.
    - **Cards (`app/components/gacha/GachaBannerCard.vue`, `app/components/gacha/GachaRateUpOps.vue`):**
      - Rate-up rendering extracted into `GachaRateUpOps` and reused by the hero (existing BEM hooks kept for tests).
      - A real `globalStartDate` always wins over the estimate; the estimate only renders when no real date exists.
      - The active CN badge now prefers the dataset's `isActive` flag (SINGLE_78_0_1) instead of the wall clock.
      - CN cards render `cnStartDate` / `cnEndDate` (CN-local, UTC+8); only EN cards fall back to `openIso` / `endIso`.
    - **i18n (`i18n/locales/en.json`):**
      - Added `gacha.upcoming.*`, `gacha.banner.nextOnGlobal`, `gacha.banner.globalEstimate`, `gacha.banner.est`; removed the unused `gacha.cnArchive.*` pagination keys; the disclaimer now explains EST dates. `i18n:check`: 688 keys.
  - **Measured Data:**
    - Cutoff: `LIMITED_73_0_1`, CN start 2026-05-01 (openTime 1777590000).
    - Upcoming: **11** banners, 2026-05-15 … 2026-10-09 (CN-local, UTC+8), first `SPECIAL_73_0_3`, last `SINGLE_78_0_1`.
    - Lag: median **163.375 days** over the latest 12 confirmed pairs (rounded to 163); the latest pair `LIMITED_73_0_1` = 166.375 days; full-history median = 181.83.
    - Estimates: `SPECIAL_73_0_3` → 2026-10-25, `LINKAGE_74_0_1` → 2026-11-11, `LIMITED_76_0_1` → 2027-01-11, `SINGLE_78_0_1` → 2027-03-21.
  - **Tests:**
    - Unit: 523 tests / 46 files (+11 window/forecast tests, +3 CN-date tests after the review fix).
    - Nuxt: 262 tests / 50 files (+1 page test, +5 card tests).
    - Total: 785 tests / 96 files; 0 skipped, 0 todo; the 20 s timeouts on the gacha page tests were removed (the slowest page test is now ~1.0 s).
    - `GachaBannerCard.test.ts` keeps all previous checks and adds EST, real-date priority, NEXT badge and CN-over-UTC date coverage.
  - **Quality Gates & Metrics:**
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `data:validate`: 0 integrity issues.
    - `i18n:check`: 688 valid keys.
    - `build`: 53.1 MB in 1m 25s (`NUXT_BUILD_DIR=.nuxt-agent`).
    - Full runs: 779/779 in 20.27 s before the review fix, 785/785 in 19.05 s after it.
  - **Review Fix (PR #83 blockers, 2026-10-21):**
    - **CN dates (`scripts/data/build-banners.ts`):** `formatCnLocalDate` derives `cnStartDate` / `cnEndDate` from `openTime` / `endTime` as UTC+8 (Asia/Shanghai) instead of slicing the UTC `openIso` / `endIso`. The rebuild changed 307 `cnStartDate` and 452 `cnEndDate` values (all +1 day), plus 2 EN `isActive` flags and `generatedAt`; names, art, rosters and counts are unchanged (861 banners, 453 CN / 408 EN).
    - **Card (`GachaBannerCard.vue`):** `formattedDates` prefers `cnStartDate` / `cnEndDate` on the CN server and falls back to `openIso` / `endIso` only for EN, so the corrected dates reach the UI.
    - **EST (`shared/utils/gacha/index.ts`):** `getEstimatedGlobalDate` adds `round(lag)` to the CN-local start (`cnStartDate`, fallback UTC+8 from `openTime`); the lag median (12 pairs) and the "real `globalStartDate` wins" rule are unchanged.
    - **Dates before → after:** `SPECIAL_73_0_3` CN 2026/05/15–2026/05/28 → 2026/05/15–2026/05/29, EST 2026-10-25 (unchanged); `LINKAGE_74_0_1` CN 2026/05/31–2026/06/14 → 2026/06/01–2026/06/15, EST 2026-11-10 → 2026-11-11; `LIMITED_76_0_1` CN 2026/07/31–2026/08/14 → 2026/08/01–2026/08/15, EST 2027-01-10 → 2027-01-11; `SINGLE_78_0_1` CN 2026/10/08–2026/10/22 → 2026/10/09–2026/10/23, EST 2027-03-20 → 2027-03-21.
    - **Tests:** restored the `2026-10-28` / `LIMITED` / `ACTIVE NOW` hero checks and added page assertions for CN `May 15`/`May 29`, `Jun 1`/`Jun 15`, `Oct 9`/`Oct 23` and EST `Oct 25`/`Mar 21`, plus unit tests for `formatCnLocalDate`, the CN-over-UTC card preference and the CN-local forecast base.
    - **Deferred:** the `ENDED` / `ACTIVE NOW` badge semantics on upcoming cards were intentionally not changed (recorded in `docs/known-issues.md`).

- **Deterministic Full Test Run: Worker Cap & Nuxt Hook Timeout (`fix/deterministic-tests`):**
  - **Context & Motivation:**
    - `npx vitest run` passed on a quiet machine but failed on files that passed in isolation. `vitest.config.ts` set neither `maxWorkers` nor `hookTimeout`, so every Nuxt test file booted a full Nuxt app with the 10 s default hook budget and the worker count followed the 16 logical cores.
  - **Diagnosis (measured 2026-10-20, 16 logical cores):**
    - Baseline on clean `main`, three runs: 96 files / 764 tests, 26.22 s, 24.20 s, 21.44 s (median 24.20 s).
    - Reproduced under load (6 CPU worker threads + 8 HTTP loops against `dev:agent` on port 3001): 8 files failed, 70 tests skipped, `Hook timed out in 10000ms` raised at `@nuxt/test-utils/dist/runtime/entry.mjs:10` (`beforeAll(setupNuxt)`), total 43.92 s.
    - `tests/unit/composables/useProfile.test.ts`: 9 test bodies total 5.4 ms, file wall time 4.38 s, so 4.37 s (99.9%) is spent before the first test. The under-load failure stack points at `beforeAll(setupNuxt)` in `@nuxt/test-utils/dist/runtime/entry.mjs:10`, so the budget is consumed by the Nuxt environment bootstrap, not the bodies.
    - `tests/unit/pages/gacha.test.ts`: file wall 12.64 s, test bodies 6.02 s. Mounting the page costs 113-334 ms per test, while the two "Show All" tests cost 2241 ms and 2216 ms (453 cards re-rendered). `JSON.parse` of the 861-record `data/banners.json` (2.09 MB) takes 6.0 ms, so dataset parsing is not the wait; the remaining ~6.6 s is transform/import/environment setup.
    - A cold first run (empty Vite cache) also timed out `tests/unit/scripts/patch-vue.test.ts` at 5000 ms (`full runPatch` file time 5.8 s), the same contention class with a short body timeout.
  - **Changes (`vitest.config.ts`):**
    - `maxWorkers = min(12, availableParallelism() - 1)` on both projects. On the 16-core dev machine this is 12; on the 4-core CI runner it keeps the default 3. Vitest requires equal `maxWorkers` for projects in the same `sequence.groupOrder`, so the unit project mirrors the nuxt cap instead of serializing the projects.
    - `hookTimeout: 30_000` on the nuxt project only; setup measured 4.3 s idle and over 10 s under load, so 30 s doubles the 10 s budget that setup exceeded.
  - **Worker matrix (same load: 6 CPU threads + 8 HTTP loops + `dev:agent`):**
    | `maxWorkers` | `hookTimeout`  | Result                         | Duration |
    | :----------- | :------------- | :----------------------------- | :------- |
    | auto         | 10 s (default) | 8 files timed out, 70 skipped  | 43.92 s  |
    | 4            | 10 s (default) | 4 files timed out, 39 skipped  | 81.26 s  |
    | 8            | 10 s (default) | 11 files timed out, 90 skipped | 78.58 s  |
    | 6            | 30 s           | 96 files / 764 passed          | 32.53 s  |
    | 12           | 30 s           | 96 files / 764 passed          | 27.68 s  |
    - 4 and 8 were rejected: with the default hook they timed out, and the smaller pools stretched the run to 78-81 s. 6 with 30 s stayed green (32.5 s) but was slower than 12 (27.7 s), so 12 is the balance.
    - The first CI run with a fixed 12 failed on the 4-core runner (`recruit.test.ts` 5000 ms, `gacha.test.ts` 20000 ms), which is why the cap is derived from the core count instead of being constant.
  - **Results:**
    - After the change, three idle runs: 18.17 s, 18.19 s, 19.21 s (median 18.19 s, 24.8% faster than the 24.20 s baseline).
    - Five consecutive green runs: 18.17 s, 18.19 s, 19.21 s, 25.82 s (under load), 21.17 s (under load).
    - Counts unchanged: unit 509 tests / 46 files, nuxt 255 tests / 50 files, total 764 tests / 96 files, 0 skipped, 0 todo.
  - **Quality Gates & Metrics:**
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `data:validate`: 0 integrity issues.
    - `i18n:check`: 688 valid keys.
    - `build`: 53.1 MB in 1m 29s (`NUXT_BUILD_DIR=.nuxt-agent`).

- **Official Banner Titles & Layered Provenance (`fix/banner-official-names`):**
  - **Context & Motivation:**
    - In `data/banners.json`, all 453 CN banners had `name.source = 'machine'`, despite 187 of them having a confirmed paired EN banner with an official English title from Yostar (e.g. `LIMITED_61_0_1` was labeled "Preaching Freedom" instead of official "Freedom of Preach" from `LIMITED_EN_36_0_1`), and 11 CN debut banners having community-curated event titles in `data/wiki-banners.json`.
    - The project's declared i18n layer order (`manual > official > wiki > machine > zh`) was bypassed because `build-banners.ts` previously passed `officialEn: null` and omitted `wikiEn` for all CN banners.
    - Task 21 enforces the programmatic priority hierarchy across all banners, provides an honest audit of skins provenance, and adds unit test coverage.
  - **Implementation Details:**
    - **I18n Layers Resolver (`scripts/data/i18n-layers.ts`):**
      - Added `wikiSource?: 'wiki' | 'community'` to `I18nResolutionOptions`.
      - Ensured that when `wikiSource` is specified, it strictly dictates `source`, while retaining automatic fallback to `isGlobal ? 'wiki' : 'community'` for operators.
    - **Banner Builder Integration (`scripts/data/build-banners.ts`):**
      - Created `enPoolMap` indexing all retained EN pools.
      - For each CN banner:
        - If paired with an EN banner (`pairedId`), extracted `officialEn = pairedEnPool.gachaPoolName`.
        - If matched with a wiki event (`wikiMatch`), extracted `wikiEn = wikiMatch.name`.
        - Passed `officialEn`, `wikiEn`, `zhText: p.gachaPoolName`, and `wikiSource: 'wiki'` into `resolveLayeredI18nString`.
      - The resolver programmatic hierarchy ensures:
        1. When `officialEn` is present, it immediately returns `source: 'official'` (superseding both wiki and machine).
        2. When `officialEn` is absent but `wikiEn` is present, it immediately returns `source: 'wiki'` (superseding machine).
        3. Only when neither is present does it fall back to `source: 'machine'`.
      - Chinese original title (`name.zh`) is strictly preserved across all banners.
      - Rebuilt `data/banners.json`.
    - **Banner Provenance Breakdown (453 CN Banners):**
      - `source: 'official'`: **187 banners** (from paired EN pools, including `LIMITED_61_0_1` -> "Freedom of Preach").
      - `source: 'wiki'`: **11 banners** (from `data/wiki-banners.json`, including `LIMITED_76_0_1` -> "Trails End Winds Rest").
      - `source: 'machine'`: **255 banners** (routine bi-weekly standard pool rotations that do not appear in event archives).
    - **Skins Audit (`data/skins.json`):**
      - 1,319 out of 1,359 skins already have `source: 'official'` from official Global `skin_table.json`.
      - The remaining 40 skins are CN-only releases with no official EN client table or wiki dataset in the project; they honestly remain `source: 'machine'` without fabrication.
    - **Unit Tests:**
      - Added 3 layer priority tests in `tests/unit/data/i18n-layers.test.ts` (verifying `official > machine`, `wiki > machine`, and machine fallback).
      - Added 1 test in `tests/unit/data/build-banners.test.ts` (verifying `LIMITED_61_0_1`, `LIMITED_76_0_1`, and 187/11/255 provenance distribution).
    - **Documentation:**
      - Updated `docs/data-banners.md` (Section 2.2 and Section 5.5).
  - **Quality Gates & Metrics:**
    - `i18n:check`: 688 valid keys.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `data:validate`: 0 integrity issues.
    - `test -- --project unit`: 509 passed across 46 files (+4 unit tests).
    - `build`: production bundle compiled cleanly.

- **Banner Composition & Real Global Dates from Wiki (`feat/banner-operators`):**
  - **Context & Motivation:**
    - In `data/banners.json`, `rateUp6` and `rateUp5` were empty for all 861 banners due to game client tables wiping `gachaPoolDetail` to `"-"`.
    - Future Global releases used an arbitrary 175-day heuristic (`calculateEstimatedGlobalDate`) and "Estimated Global" toggle, which violates AGENTS.md §0 (zero unverified guesswork).
    - Cross-server pairing was restricted to 25 limited pools via `LMTGSID`, leaving all standard, joint operation, and rerun banners unpaired.
    - Task 20 ingests community-curated banner archives from `arknights.wiki.gg` to populate real banner composition and official historical Global dates.
  - **Implementation Details:**
    - **Wiki Scraping & Parser Pipeline (`scripts/data/fetch-wiki-banners.ts`):**
      - Fetched 8 banner archive pages (`Headhunting/Banners/2020` through `2026` + `Headhunting/Banners/Upcoming`) using User-Agent `ArknightsCalculator-Build/1.0`. Cached locally in `.cache/wiki/banners/`.
      - Parsed 417 wiki `{{Banners cell}}` blocks into structured records.
      - Implemented `normalizeOperatorName` with diacritics stripping (`Młynar` -> `char_4064_mlynar`, `Eyjafjalla the Hvít Aska` -> `char_1016_agoat2`).
      - Verified 2,645 total operator references against `data/operators-index.json`: **0 unmapped operator names** (100% resolution).
      - Saved structured intermediate artifact `data/wiki-banners.json` (284 KB, CC-BY-SA 4.0).
      - Added npm script `"data:wiki-banners": "jiti scripts/data/fetch-wiki-banners.ts"`.
    - **Banner Schema Extensions (`shared/schemas/banner.ts`):**
      - Added `globalStartDate: z.string().optional()`, `globalEndDate: z.string().optional()`, `primaryRateUp6: z.string().optional()`, `secondaryRateUp6: z.array(z.string()).default([])` to `GachaBannerSchema`.
    - **Banner Dataset Builder (`scripts/data/build-banners.ts`):**
      - Integrated `wiki-banners.json` into pure function `buildBannersFromTables` (with graceful fallback to `[]` when absent, preserving offline test execution).
      - Stitched CN pools by exact date (Beijing `UTC+8` and `UTC`) and EN pools by exact date (Pacific `UTC-7` and `UTC`) with ruleType disambiguation.
      - **CN matching**: 198 pools matched (195 with composition, 187 with real Global dates).
      - **EN matching**: 401 pools matched (398 with composition, 97.5% coverage).
      - **Cross-server pairing**: Formed **187 CN <-> EN pairs** across all pool families (up from 25 limited-only pairs).
      - **LMTGSID Cross-check**: All 25 verified limited pairs matched 1:1 with **0 LMTGSID discrepancies**.
      - Rebuilt `data/banners.json`.
    - **Elimination of the 175-Day Heuristic:**
      - Removed `calculateEstimatedGlobalDate` from `shared/utils/gacha/index.ts`.
      - Removed `estimatedGlobal` toggle and options from `app/pages/gacha.vue` and `app/components/gacha/GachaBannerCard.vue`.
      - Global dates displayed in UI reflect only real official wiki dates; unreleased CN banners cleanly omit the Global date line without speculation.
      - Updated localization in `i18n/locales/en.json` (`gacha.dates.global`, `gacha.banner.primaryRateUp`, `secondaryRateUp`, `otherSixStar`).
    - **UI Presentation (`app/components/gacha/GachaBannerCard.vue`):**
      - Formats real `globalStartDate` and `globalEndDate` when present.
      - Renders featured operators with avatars, names, and tactical badges: primary 6★, other 6★, secondary/sparkable 6★ reruns, and 5★ operators.
      - Hides operator section entirely when no rate-ups exist (`.gacha-banner--no-rateup`).
    - **Validation (`scripts/data/validate-data.ts`):**
      - Added referential integrity validation for all operator IDs in `rateUp6`, `rateUp5`, `primaryRateUp6`, `secondaryRateUp6` against `operators-index.json`.
      - Added pairing validation confirming `pairedBannerId` references valid banner IDs.
    - **Unit Tests:**
      - Created `tests/unit/data/fetch-wiki-banners.test.ts` (9 tests: fixtures, parsing, diacritics mapping, 0 heuristic check, 100% offline).
      - Updated `tests/unit/components/gacha/GachaBannerCard.test.ts` (13 tests).
      - Updated `tests/unit/data/build-banners.test.ts` (17 tests).
      - Updated `tests/unit/shared/gacha.test.ts` (33 tests).
      - Updated `tests/unit/pages/gacha.test.ts` (9 tests).
  - **Quality Gates & Metrics:**
    - `i18n:check`: 689 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `data:validate`: 100% valid (0 integrity issues).
    - `test`: 96 test suites passed (752/752 tests).
    - `build`: production bundle compiled cleanly.

- **Banner Artwork: Ingestion, 480px WebP Optimization, Delivery & Presentation (`feat/banner-art`):**
  - **Context & Motivation:**
    - Gacha banners lacked artwork completely, showing a text placeholder frame ("ARKCALC // BANNER").
    - Raw upstream banner PNGs in `fexli/ArknightsResource` (gacha/) weigh 1.2–1.7 MB per banner, causing unacceptable data consumption (>25 MB per page) on slow connections.
    - Task 19 ingests banner arts, generates lightweight 480px WebP thumbnails (~39 KB, 35x size reduction), publishes them to `Migetsu/arkcalc-assets`, and renders them in `GachaBannerCard.vue` with lazy loading and responsive fallback.
  - **Implementation Details:**
    - **Dependency Decision (`sharp`):**
      - Explicitly added `"sharp": "^0.35.5"` to `devDependencies` in `package.json` to eliminate silent reliance on transitive dependency from `@nuxt/image` / `ipx`.
    - **Banner Art Resolution & Candidate ID Helper (`shared/utils/gacha/index.ts`):**
      - Implemented pure function `getBannerArtCandidates(id, server)`: for CN returns pool ID directly; for EN strips `_EN` suffix/infix (e.g. `NORM_EN_24_0_2` -> `NORM_24_0_2`) with raw fallback.
    - **Schema & Asset Resolver Integration (`shared/schemas/banner.ts`, `shared/utils/resolveAsset.ts`):**
      - Added `hasArt: z.boolean().default(false)`, `artId: z.string().optional()`, `bannerArt: z.string().optional()` to `GachaBannerSchema`.
      - Added `'banner'` to `AssetKind` in `resolveAsset.ts` with multi-tier candidate resolution:
        1. jsDelivr `Migetsu/arkcalc-assets@{OPTIMIZED_ASSETS_COMMIT}/banners/{id}.webp`
        2. jsDelivr `fexli/ArknightsResource@{FEXLI_REPO_COMMIT}/gacha/{id}.png`
        3. Statically `fexli/ArknightsResource/{FEXLI_REPO_COMMIT}/gacha/{id}.png`
    - **Asset Processing & Publication (`scripts/data/build-banner-thumbs.ts`):**
      - Built automated pipeline fetching 304 unique matched banner arts from `fexli/ArknightsResource`, converting each with Sharp into 480px WebP (quality: 80, effort: 4).
      - Published 304 `.webp` files (total 11.68 MB, avg 39.3 KB) to `Migetsu/arkcalc-assets` (commit `fb1b4d1fbcf948a59b45500ceaeb1efe6de5a5a1`), well under the 50 MB threshold.
      - Generated `data/banner-arts.json` manifest.
      - Pinned new commit in `shared/utils/resolveAsset.ts` and verified live HTTP 200 responses via jsDelivr CDN.
    - **Banners Builder (`scripts/data/build-banners.ts`):**
      - Injected `safeArtIds` matching into `buildBannersFromTables`, setting `hasArt: true` and `artId` for 304 CN banners and 31 EN banners.
    - **UI Presentation (`app/components/gacha/GachaBannerCard.vue`):**
      - Rendered banner artwork with `loading="lazy"`, `decoding="async"`, `object-fit: cover`, and graceful fallback to the existing styled placeholder on `@error` or when `hasArt: false`.
      - Responsive: 100% width on mobile, 0 horizontal overflow at 360px.
    - **Unit Tests:**
      - Added `getBannerArtCandidates` test suite in `tests/unit/shared/gacha.test.ts` (CN vs EN, stripping `_EN`, invalid inputs).
      - Added banner art tests in `tests/unit/components/gacha/GachaBannerCard.test.ts` (rendering with lazy loading, placeholder fallback when `hasArt: false`, and `@error` fallback).
      - Added banner art resolution tests in `tests/unit/shared/resolveAsset.test.ts` (WebP CDN, fexli PNG fallback, EN stripping, URL encoding).
      - Added banner art builder tests in `tests/unit/data/build-banners.test.ts` (verifying `hasArt` and `artId` without filesystem/.cache dependencies).
    - **Documentation:**
      - Updated `docs/assets.md` with banner art kind, CDN paths, and publication workflow.
      - Updated `docs/data-banners.md` with `hasArt` and `artId` fields.
  - **Quality Gates & Metrics:**
    - `i18n:check`: 685 valid keys.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test -- --project unit`: 495 passed across 45 test files.
    - `data:validate`: 100% valid.
    - `build`: production bundle compiled cleanly.

- **Skins & Banners Machine Translation Pipeline (`feat/i18n-skins-banners`):**
  - **Context & Motivation:**
    - `data/skins.json` contained 203 fields with `source: 'pending'` across 72 CN-only skins that were never translated because the translation collector only scanned operators and constants (known issue 15).
    - `data/banners.json` contained 453 CN banner names (105 unique Chinese titles) that lacked localized `I18nString` schemas and machine translations.
    - Task 18 extends the Gemini machine translation pipeline to scan, deduplicate, translate, and import skins and banners into the layered i18n architecture.
  - **Implementation Details:**
    - **Banner Schema Migration (`shared/schemas/banner.ts`):**
      - Migrated `GachaBannerSchema.title`, `GachaBannerSchema.name`, `BannerSummarySchema.name`, and `NextBannerSummarySchema.name` to `I18nStringSchema`.
    - **Banners Builder (`scripts/data/build-banners.ts`):**
      - Integrated `loadI18nLayersContext` and `resolveLayeredI18nString` with key `banner.${id}.name`.
      - EN banners resolve with `officialEn: p.gachaPoolName` -> `source: 'official'`.
      - CN banners resolve through layered chain -> `source: 'machine'` when in machine dictionaries, or `pending` fallback.
    - **UI Localization & Badges:**
      - `app/components/gacha/GachaBannerCard.vue`: computes `bannerTitle` using `resolveI18nString(props.banner.title, locale.value as 'en' | 'zh')`, renders `<AkTranslationBadge>` for `pending` and `machine` translations in `gacha-banner__badge-bar`.
      - `app/pages/gacha.vue`: resolves `currentEnBannerTitle` with `<AkTranslationBadge>`.
    - **Collector & Importer (`scripts/data/translate-missing.ts`, `mt-batch.ts`, `mt-prompt.ts`):**
      - Added untranslated types: `'skin_name'`, `'skin_brand'`, `'skin_desc'`, `'skin_dialog'`, `'skin_obtain'`, `'banner_name'`.
      - Extracted pure collection functions `collectUntranslatedFromSkins` and `collectUntranslatedFromBanners` supporting in-memory fixtures without filesystem or `.cache` dependencies.
      - Integrated collection into `collectUntranslatedItems`: scanned 203 skin fields (129 unique templates) and 453 CN banners (105 unique templates) = 234 unique templates.
      - Updated `importBatches` to load, merge, and save `data/i18n/machine/skins.json` (203 entries) and `data/i18n/machine/banners.json` (453 entries).
      - Incremental batch streaming: updated `runTranslation` and `translate-with-gemini.ts` to persist batches to disk immediately upon completion with resilient retry backoff (up to 8 retries).
    - **Live Translation Execution:**
      - Executed `npm run data:translate:all` using `gemini-3.5-flash-lite`.
      - 234 items translated across 4 batches, 0 items quarantined, 0 errors.
      - Rebuilt `data/skins.json` (`npm run data:skins`) and `data/banners.json` (`npm run data:banners`).
      - Verified 100% elimination of pending strings: 0 pending across skins and banners. Re-running analysis yields 0 untranslated strings (idempotency verified).
    - **Unit Tests:**
      - `tests/unit/data/translate-skins-banners.test.ts` (3 tests: skin field collection/deduplication, CJK filtering, banner deduplication without `.cache`).
      - `tests/unit/components/gacha/GachaBannerCard.test.ts` (updated to `I18nString`, added badge tests for `PENDING` and `MT`).
      - `tests/unit/data/build-banners.test.ts` (updated for `I18nString` on `currentEnBanner?.name.en`).
      - `tests/unit/shared/gacha.test.ts` (updated mock banner titles with `mockI18n`).
      - `tests/unit/scripts/mt-batch.test.ts` (verified schema acceptance of skin and banner types).
    - **Documentation:**
      - Updated `docs/i18n-machine-translation.md` with skin/banner types, dictionaries, and 0 pending status.
      - Updated `docs/data-banners.md` with `I18nString` specifications.
      - Updated `docs/known-issues.md` marking item 15 as Resolved.
  - **Quality Gates & Metrics:**
    - `i18n:check`: 685 valid keys.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 736 tests passed across 95 test files.
    - `data:validate`: 100% valid.
    - `build`: production bundle compiled cleanly.

- **CI Stabilization: Cache Decoupling & E2E OOM Resolution (`fix/ci-green`):**
  - **Context & Motivation:**
    - CI was failing on GitHub Actions since Task 14 due to two independent issues:
      1. `tests/unit/data/build-banners.test.ts` crashed with `Error: EN gacha_table not found at <repo>/.cache/raw/en/gacha_table.json` because CI runs without `.cache`.
      2. Playwright E2E smoke test crashed with `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory` during `npm run build` inside `webServer.command`.
  - **Implementation Details:**
    - **Cache Decoupling (`scripts/data/build-banners.ts`):**
      - Extracted pure calculation function `buildBannersFromTables(enRaw, cnRaw, options)` accepting in-memory `RawGachaTable` objects without filesystem dependencies.
      - File reading from `.cache/raw` isolated to `buildBannersDataset()` for CLI execution (`npm run data:banners`).
      - Exported `RawGachaPool` and `RawGachaTable` interfaces for clean typing.
    - **Unit Test Decoupling (`tests/unit/data/build-banners.test.ts`):**
      - Migrated pipeline tests to invoke `buildBannersFromTables` with self-contained, realistic `RawGachaTable` fixtures covering starter pools, perpetual pools, standard pools, and matched limited pools.
      - Migrated catalog validation tests to assert directly against committed `data/banners.json`.
      - Verified zero reliance on `.cache`: when `.cache/raw` and `.cache/penguin` were renamed, all 94 test files (731 tests) passed 100%.
    - **Audit of Other Build Scripts:**
      - Audited `build-constants.ts`, `build-handbook.ts`, `build-items.ts`, `build-ranges.ts`, `build-recipes.ts`, and `fetch-penguin.ts`. Verified no tests attempt to read missing `.cache` directories.
    - **E2E OOM Root Cause & Fix:**
      - Root Cause: In Nuxt SSR, 864+ operator and handbook JSON chunks are bundled into the Nitro server bundle using Rollup. The AST and module graph for 864 chunks peaks at ~2.3 - 2.5 GB of heap memory. On 64-bit Linux runners, Node's default heap limit is 2048 MB, causing V8 GC allocation failure at 2042 MB during `Building Nuxt Nitro server`.
      - Fix:
        1. Added `NODE_OPTIONS: '--max-old-space-size=4096'` at the workflow level in `.github/workflows/ci.yml`.
        2. Set `sourcemap: false` in `nuxt.config.ts`, reducing memory overhead during bundling.
        3. Increased Playwright `webServer.timeout` in `playwright.config.ts` from 120s to 180s for runner scheduling variance.
  - **Quality Gates & Metrics:**
    - `i18n:check`: 685 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 731 passed across 94 test files with missing/renamed `.cache`.
    - `data:validate`: 100% valid.
    - `build`: production bundle compiled cleanly in 58.2s (with 4096MB) and 1m 00s (with 2560MB).

- **Supabase Foundation: Auth, Profile Schema, and Strict RLS (`feat/supabase-foundation`):**
  - **Context & Motivation:**
    - Task 16 establishes the Supabase foundation for cloud account synchronization and authentication per AGENTS.md §4 and §14.
  - **Implementation Details:**
    - **Client Setup (`@nuxtjs/supabase` v2.1.0):**
      - Installed `@nuxtjs/supabase` and configured in `nuxt.config.ts` (`redirect: false`, `url`, `key`).
      - Client uses only the public anon key. `service_role` is forbidden per §4.
    - **Database Migration (`supabase/migrations/0001_initial_profiles.sql`):**
      - `public.profiles` table: `id` (references `auth.users(id)` ON DELETE CASCADE), `display_name`, `created_at`, `updated_at`.
      - Strict Row-Level Security (RLS) enabled and forced. Authenticated users can only read, update, and insert their own row (`(select auth.uid()) = id`). Anon access denied.
      - Triggers: `on_auth_user_created` calls `handle_new_user()` to automatically populate profile row upon signup; `on_profile_updated` maintains `updated_at`.
      - Successfully applied and verified against the live project via Supabase MCP (`apply_migration`, `execute_sql`).
    - **Typed Data Layer & Composable:**
      - `app/types/database.types.ts`: TypeScript Database schema for Supabase client.
      - `shared/schemas/profile.ts`: Pure Zod schemas (`RawProfileSchema`, `ProfileSchema`) and `mapRawProfile`.
      - `app/composables/useProfile.ts`: Composable managing `user`, `profile`, `isAuthenticated`, `userId`, `userEmail`, `loading`, `error`, `fetchProfile`, `updateDisplayName`, `signInWithEmail`, `signUpWithEmail`, `signOut`.
    - **UI Overhaul (`app/components/sync/SyncAccountModal.vue`):**
      - Added Email / Cloud Account tab as default active tab with full PRTS styling.
      - Four reactive states: Unauthenticated (Sign In / Register sub-tabs), Loading (`CONNECTING...`), Authenticated (account card, display name, user ID, email, Sign Out), and Error alert.
      - Maintained Yostar, JSON, and Demo tabs completely intact.
    - **Localization (`i18n/locales/en.json`):**
      - Added 16 keys under `syncModal.tabs.email` and `syncModal.auth.*` (685 keys verified).
    - **Documentation:**
      - Created comprehensive architectural guide `docs/supabase.md`.
  - **Quality Gates & Metrics:**
    - `i18n:check`: 685 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 729 passed across 94 test files (+19 new unit tests).
    - Live verification: verified live REST endpoint (200 OK, RLS blocks anon), Auth endpoint, trigger execution, and cascade deletion.
    - Manual approval status: PR opened and left pending owner review per AGENTS.md §14.

- **Banners Page Overhaul & Chronological CN Archive (`feat/banners-page`):**
  - **Context & Motivation:**
    - Task 15 overhauls `app/pages/gacha.vue` and `app/components/gacha/GachaBannerCard.vue` to consume the real game dataset from `data/banners.json` generated in Task 14.
    - Previous UI used hardcoded placeholder banner entries and lacked date formatting, active banner indicators, and performance safeguards for large timelines.
  - **Implementation Details:**
    - **Display Hierarchy (Owner Product Decision):**
      - Top Hero Highlight: Global (EN) Banner (`meta.currentEnBanner`), displaying current active pool `LIMITED_EN_42_0_1` ("Sealed With Time") with human-readable end date (`Oct 28, 2026`) and countdown badge. Clicking or selecting binds it directly to the gacha calculator.
      - CN Archive: 453 CN banners sorted strictly ascending by start date (`openTime`), oldest at top (`NORM_0_1_1`, `2019-01-29`), newest at bottom (`DOUBLE_78_0_2`, `2026-10-21`).
      - Active CN Banners: Currently active CN banners (`DOUBLE_77_0_5`, `SINGLE_78_0_1`, `CLASSIC_DOUBLE_78_0_1`) are highlighted with an `ACTIVE NOW` badge.
    - **Proven "Not on Global yet" Badge Scope:**
      - Evaluated via `isProvenNotOnGlobal(banner)`: strictly true for `server === 'cn' && ruleType === 'LIMITED' && !pairedBannerId`.
      - Exactly 1 out of 453 banners receives this badge: `LIMITED_76_0_1` ("车辙与风的归所", `LMTGS_COIN_7601`).
      - Non-limited banners (`NORM`, `SINGLE`, `DOUBLE`, `CLASSIC`) have `pairedBannerId === null` due to schedule divergence and receive zero guesswork badges (AGENTS.md §0).
    - **Date Normalization & Locale Utilities (`shared/utils/gacha/index.ts`):**
      - `formatHumanDate(dateInput, locale = 'en-US')`: added UTC normalization for date-only strings (`YYYY-MM-DD` / `YYYY/MM/DD`) to prevent timezone day shift.
      - `formatBannerDateRange(startInput, endInput, locale = 'en-US')`: formats clean ranges (e.g. `Oct 14 – Oct 28, 2026`).
      - `getBannerLifecycleStatus(banner, nowSec)`: determines `'active' | 'upcoming' | 'ended'`.
    - **Empty Rate-Up Handling (`app/components/gacha/GachaBannerCard.vue`):**
      - Detects when `rateUp6` and `rateUp5` are empty arrays (`hasContent === false`).
      - Completely omits the rate-up operators block and applies `.gacha-banner--no-rateup` for a compact, single-column design.
    - **Performance & Incremental Rendering (`app/pages/gacha.vue`):**
      - Chunked rendering with `PAGE_SIZE = 20` and `visibleCount = ref(20)`. Initial load renders 20 cards.
      - Added "Show More (+20)" and "Show All (453)" controls. Pagination resets upon changing type filter.
    - **Localization (`i18n/locales/en.json`):**
      - Added keys under `gacha.currentBanner`, `gacha.cnArchive`, and `gacha.banner`.
  - **Quality Gates & Metrics:**
    - `i18n:check`: 669 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 710 tests passed across 91 suites (+15 unit tests).
    - `build`: production bundle compiled successfully.

- **Banners Dataset from Official Game Data (`feat/banner-dataset`):**
  - **Context & Motivation:**
    - `data/banners.json` previously contained 4 hand-written stubs with missing Global (EN) dates, no machine-readable timestamps, and no verification.
    - Task 14 replaces stubs with a typed, validated dataset generated directly from official game tables (`.cache/raw/{cn,en}/gacha_table.json`).
  - **Implementation Details:**
    - **Zod Schemas (`shared/schemas/banner.ts`):**
      - Defined `BannerServerSchema` (`'cn' | 'en'`), `BannerSummarySchema`, `NextBannerSummarySchema`, `BannersMetaSchema`, and `BannersDatasetSchema`.
      - Updated `GachaBannerSchema` with machine-readable timestamps (`openTime`, `endTime`, `openIso`, `endIso`), localized names, `ruleType`, `durationDays`, `isActive`, `lmtgsid`, `pairedBannerId`, `isNextEnBanner`, preserving backward compatibility for existing calculator tests.
    - **Build Script (`scripts/data/build-banners.ts`):**
      - Filters out starter pools (`BOOT_*`, `newbee*`) and perpetual returning pools (`RETURN_EN_41_0_1`, `RETURN_71_0_1`) via a 180-day / `BACKFLOW` threshold.
      - Retains 408 EN and 453 CN pools (861 total banners).
      - Sorts both arrays chronologically ascending by `openTime` (oldest first).
      - Server matching: matches 25 out of 25 LIMITED pools via commemorative coin ID (`LMTGSID`).
      - Identifies Next EN Limited Banner as `LIMITED_76_0_1` ("车辙与风的归所", `LMTGS_COIN_7601`).
      - Identifies active EN banner (`LIMITED_EN_42_0_1`, "Sealed With Time") and end timestamp (`2026-10-28T10:59:59.000Z`).
      - Positional benchmark: tested on LIMITED pools (25/25 matches), proved that non-limited pools (`SINGLE`, `DOUBLE`, `NORMAL`) diverge due to Yostar event reordering and schedule changes; strictly omitted unverified guesswork (`pairedBannerId: null` for non-limited).
      - Documented why `rateUp6`/`rateUp5` default to `[]` due to modern client tables using `gachaPoolDetail: "-"`.
      - Added npm script `"data:banners": "jiti scripts/data/build-banners.ts"`.
    - **Data Integrity Validation (`scripts/data/validate-data.ts`):**
      - Added Step 9 validating `data/banners.json`: schema, ID uniqueness, interval sanity (`openTime < endTime`), absence of perpetual pools (> 180 days / `BACKFLOW`), chronological sorting, meta references.
    - **Dataset Size Impact (AGENTS.md §14):**
      - Generated `data/banners.json` (1.14 MB).
      - Directory size grew from 38.56 MB to 39.65 MB (+2.82%), well below the 25% threshold in AGENTS.md §14.
    - **Documentation:**
      - Created `docs/data-banners.md` with complete architecture, 25 verified LIMITED pairs table, and positional analysis.
      - Updated `docs/known-issues.md` (marked banner dataset issue as Resolved).
      - Updated `docs/operator-wiki-audit.md` (P3.3 status).
    - **Testing:**
      - `tests/unit/data/build-banners.test.ts` (12 tests covering filters, sorting, active banner detection at fixed timestamp `1792414109`, 25/25 LMTGSID pairs, positional benchmark).
      - All 91 unit test suites passed (695/695 tests).
  - **Quality Gates & Metrics:**
    - `npm run data:validate`: passed (861 banners checked, 0 issues).
    - `npm run data:banners`: passed.
    - `npm run test`: passed (695/695 unit tests).

- **Recruit Tags Cross-Linking & Query Pre-population (`feat/recruit-tag-links`):**
  - **Context & Motivation:**
    - Tactical tags displayed on the operator page (`AkOperatorInfoPanel.vue`) were previously static chips with no cross-linking to the Recruitment Matrix (`app/pages/recruit.vue`).
    - The recruit page did not read `route.query.tags`, preventing direct links and sharing from populating recruitment calculations.
    - Addressed Task 13 (and closed P3.2 in `docs/operator-wiki-audit.md`): linking valid recruitment tags to `/recruit?tags=<tag>`, pre-populating recruit calculator tags, capping at 5 tags with `AkAlert` warning, and gracefully isolating non-recruit tags (`Soar`).
  - **Implementation Details:**
    - **Tag Validation Utilities (`shared/utils/recruit/tagValidation.ts`):**
      - `RECRUIT_TAG_NAMES`: canonical set of 29 valid recruitment tags.
      - `isRecruitTag(tagName)`: strict type guard distinguishing recruit tags from non-recruit tags (e.g. `Soar` for CN operators Angelina the Mellow Wish, Kal'tsit Esperanta, Contrail, Tippi).
      - `parseRecruitTagsQuery(rawQuery, maxTags)`: parses comma-separated or multi-query tag inputs, deduplicates preserving order, isolates valid tags from ignored tags, detects truncation when `validTags.length > maxTags`, and caps `appliedTags` to `maxTags`.
    - **Recruit Store (`app/stores/recruit.ts`):**
      - Added `setSelectedTags(tags: string[])` action ensuring applied query tags are clamped to `MAX_RECRUIT_TAGS` (5) and trigger combination recalculation.
    - **Recruit Page (`app/pages/recruit.vue`):**
      - Added reactive synchronization with `route.query.tags` using `parseRecruitTagsQuery`.
      - Renders `<AkAlert>` warning banner (`variant="warning"`) with title `recruit.queryTruncatedTitle` and message listing applied tags when input exceeds 5 tags.
      - Resets both selected tags and truncation alert on `resetTags` click.
    - **Operator Dossier Panel (`app/components/operators/AkOperatorInfoPanel.vue`):**
      - Each recruit tag renders as an interactive `<NuxtLink>` to `localePath({ path: '/recruit', query: { tags: tag } })`.
      - Non-recruit tag `Soar` renders as a static `<AkBadge>` without link.
      - Added scoped BEM styles for `.ak-operator-info-panel__tag-link` with hover states and accessible focus rings.
    - **Localization (`i18n/locales/en.json`):**
      - Added `operators.detail.info.recruitTagTooltip`, `recruit.queryTruncatedTitle`, and `recruit.queryTruncatedWarning`.
    - **Testing:**
      - `tests/unit/shared/recruit/tagValidation.test.ts` (10 tests).
      - `tests/unit/pages/recruit.test.ts` (6 tests).
      - `tests/unit/components/operators/AkOperatorInfoPanel.test.ts` (2 tests).
      - `tests/e2e/recruit.spec.ts` (+2 E2E tests for query params and truncation warning).
      - `tests/e2e/operator-detail.spec.ts` (+1 E2E test for tag link click navigation).
  - **Quality Gates & Metrics:**
    - `npm run i18n:check`: passed (654 valid keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: 90 test suites passed (683/683 tests passed, +17 new tests).
    - `npm run build`: production build passed.
    - `playwright test`: passed (recruit, operator-detail, and layout-sanity across 360px..1920px).

- **Operator Dossier UI Panel (`feat/operator-dossier-ui`):**
  - **Context & Motivation:**
    - The operator handbook dataset (`data/handbook/<charId>.json`) was partitioned into individual files in Task 11. Task 12 implements the interactive UI on the operator detail page ("Dossier" tab), presenting biographical profiles, tactical physical assessments, and archival narrative lore.
  - **Implementation Details:**
    - **Composable (`app/composables/useOperatorHandbook.ts`):**
      - Created `useOperatorHandbook` with asynchronous on-demand chunk loading via dynamic import (`import('../../data/handbook/${cleanId}.json')`).
      - Caches loaded entries in a runtime `Map<string, OperatorHandbook>` so repeat navigation incurs zero network or bundle overhead.
      - Returns `null` cleanly for operators without separate handbook records (e.g. Amiya Guard/Medic patch forms `char_1001_amiya2` / `char_1037_amiya3`).
      - SSR-friendly via `useAsyncData`.
    - **Pure Story Logic Core (`shared/utils/handbook.ts`):**
      - `getStorySortOrder`: assigns canonical display weights (Basic Info: 10, Profile: 20, Clinical Analysis: 30, Originium Arts Rating: 35, Archive Files 1–5: 40–80, Promotion Record: 90).
      - `sortHandbookStories`: sorts stories into canonical lore order with stable chronological ordering for ties.
      - `isPatchStory`: identifies class-conversion form stories by `unlockType === 'PATCH'` or `patchCharId`.
      - `getPatchFormLabel`: maps patchCharIds to readable class forms (`char_1001_amiya2` -> Guard, `char_1037_amiya3` -> Medic).
      - `splitHandbookStories`: cleanly splits stories into standard archival records and class conversion records.
    - **UI Component (`app/components/operators/AkOperatorDossierPanel.vue`):**
      - Basic Profile section: responsive grid of vital statistics with localized field titles (`resolveI18nString(field.title)`) without hardcoded English, and provenance translation badges (`<AkTranslationBadge>`) explicitly imported.
      - Physical Evaluation section: tactical assessment cards styled with amber accent borders and mono evaluation ratings.
      - Archive Stories section: collapsible accordions with first story expanded by default, formatted prose preserving newlines (`white-space: pre-wrap`), unlock condition badges (Trust %, Elite/Level, Direct Access), and translation provenance indicators.
      - Class Conversion Records section: separated group with cyan accent, target form badge (`Form: Guard`, `Form: Medic`), and full lore logs.
      - Clean empty handling: renders nothing (no empty boxes, broken borders, or layout shifts) when `handbook` is null.
      - Styled in scoped SCSS with BEM and design tokens, fully responsive down to 360px without horizontal scroll.
    - **Integration (`app/components/operators/AkOperatorInfoPanel.vue`):**
      - Embedded `<AkOperatorDossierPanel :char-id="operator.id" />` under metadata and item usage cards.
    - **Localization (`i18n/locales/en.json`):**
      - Added 19 keys under `operators.detail.dossier` for section headers, tags, form labels, and unlock conditions.
    - **Unit Tests:**
      - `tests/unit/components/operators/AkOperatorDossierPanel.test.ts` (6 tests: profile/physical rendering, story order, patch stories, empty state handling, translation badge rendering for CN-only Makoto, and accordion toggle).
      - `tests/unit/composables/useOperatorHandbook.test.ts` (5 tests: fetch, caching, null handling for missing files, empty input handling, reactive async data).
      - `tests/unit/components/operators/AkOperatorInfoPanel.test.ts` (integration test).
      - `tests/unit/shared/handbook.test.ts` (+4 tests for sorting and splitting).
    - **Documentation:**
      - Updated `docs/data-handbook.md` with canonical story ordering rules and UI integration architecture.
      - Marked P2 dossier item as completed in `docs/operator-wiki-audit.md`.
  - **Quality Gates & Metrics:**
    - `npm run i18n:check`: passed (651 valid keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: 88 test suites passed (666/666 tests passed, +17 new tests).
    - `npm run build`: production build passed.

- **Operator Handbook Per-Operator Split (`feat/operator-handbook-split`):**
  - **Context & Motivation:**
    - The initial implementation generated a monolithic `data/handbook.json` (10.97 MB). Loading this monolithic file on the operator detail page would consume ~11 MB of bandwidth for every operator page visit, which is unacceptable for mobile and slow connections.
    - Split the dataset into individual files `data/handbook/<charId>.json` (432 files, avg ~25.2 KB), mirroring `data/operators/*.json`.
  - **Implementation Details:**
    - **ETL Pipeline (`scripts/data/build-handbook.ts`):**
      - Creates `data/handbook/` directory and writes 432 deterministic files `data/handbook/<charId>.json`.
      - Automatically deletes legacy monolithic `data/handbook.json` and purges any stale files.
      - Measures and logs dataset metrics: min (10.62 KB, Castle-3), avg (25.17 KB), max (47.45 KB, Cello / Virtuosa). Total dataset volume is 10.62 MB (11,135,188 bytes).
    - **Validator Integration (`scripts/data/validate-data.ts`):**
      - Section 8 rewritten to scan `data/handbook/`, validate each file against `OperatorHandbookSchema`, enforce referential integrity across all 434 operators in `data/operators/` (432 present, 2 expected absent Amiya patch forms), ensure `data/handbook.json` does not exist, and verify 0 CJK characters in `.en`.
    - **Unit Tests (`tests/unit/shared/handbook.test.ts`):**
      - Updated suite (15 tests) verifying all 432 files pass schema validation, confirming legacy file removal, and performing strict field-by-field parity check on `char_002_amiya.json` (6 stories, exact profile/physicalExam fields, PATCH form links) proving data was completely unchanged.
    - **Approved §14 Exception (`docs/known-issues.md`):**
      - Formally documented the approved +39.3% (+10.97 MB) size growth exception for operator archival lore approved by the project owner on 2026-10-19.
    - **Documentation:**
      - Updated `docs/data-handbook.md` with the per-operator loading architecture.
  - **Quality Gates & Metrics:**
    - `npm run data:handbook`: passed (432 files, avg 25.17 KB).
    - `npm run data:validate`: passed (432 files checked, 0 errors).
    - `npm run i18n:check`: passed (632 valid keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: 85 test suites passed (649/649 tests passed, +1 test).
    - `npm run build`: production build passed.

  - **Context & Motivation:**
    - Operator lore, biographical profiles, physical evaluations/combat assessments, and archival stories were previously unextracted from game tables (`.cache/raw/{en,cn}/handbook_info_table.json`) and absent from `data/` (Audit row P2).
    - In accordance with `AGENTS.md` §3 and §13, a dedicated, standalone dataset `data/handbook.json` was designed for on-demand lazy loading in the forthcoming operator dossier UI (Task 11).
  - **Implementation Details:**
    - **Schemas (`shared/schemas/handbook.ts`):**
      - Defined strict Zod schemas and inferred TypeScript types: `HandbookProfileSchema`, `HandbookPhysicalExamSchema`, `HandbookStorySchema`, `OperatorHandbookSchema`, `HandbookDatasetSchema`, and `HandbookItemSchema`.
      - Exported via `shared/schemas/index.ts`.
    - **Parsing & Filtering Core (`shared/utils/handbook.ts`):**
      - `parseTaggedSection`: parses `[Tag] Value` (EN) and `【Tag】 Value` (CN). Robustly handles edge cases where the tag line is empty and content appears on subsequent lines (e.g. Amiya `[Infection Status]`).
      - `isHandbookStub`: detects and drops useless question-mark placeholders (e.g. `？？？` with ` ？？？？？？\n`).
      - `isDuplicateStory`: detects exact duplicates by title and content (e.g. Amiya's second "Physical Exam" and "Profile"), while preserving legitimate updated stories (e.g. Amiya's updated "Basic Info" with height 150cm).
      - `TAG_KEY_MAP`: 100% mapped dictionary covering standard biographical tags, robot engineering metrics (Lancet-2, Castle-3, THRM-EX), and collab academic metrics (Persona).
    - **ETL Pipeline (`scripts/data/build-handbook.ts`):**
      - Created deterministic build script mapped to `npm run data:handbook`.
      - Processed 432 operators (415 EN + 17 CN-only).
      - Deduplicated 2 redundant stories and stripped 1 question-mark stub.
      - Preserved Amiya's alternative form records (`char_1001_amiya2`, `char_1037_amiya3`) with `unlockType: 'PATCH'` and `patchCharId`. No synthetic top-level records created, adhering to rule 7.
      - Resolved CN-only operators via `resolveLayeredI18nString` with `source: 'pending'` and `'[Pending Translation]'` in `.en` (0 CJK characters in `.en`).
    - **Validator Integration (`scripts/data/validate-data.ts`):**
      - Added Section 8 verifying `HandbookDatasetSchema`, 100% referential integrity with `data/operators/`, and strict check preventing CJK characters from appearing in `.en`.
    - **Unit & Integration Tests (`tests/unit/shared/handbook.test.ts`):**
      - 14 tests verifying parsing utilities, edge cases, schema conformance, Amiya structured fields and PATCH records, CN-only operator fallback, and non-standard robot specifications.
    - **Documentation:**
      - Created `docs/data-handbook.md` and updated `docs/operator-wiki-audit.md` (row P2).
  - **Quality Gates & Metrics:**
    - `npm run data:handbook`: passed (432 operators, 2 duplicates dropped, 1 stub dropped).
    - `npm run data:validate`: passed (432 handbooks checked, 0 errors).
    - `npm run i18n:check`: passed (632 valid keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: 85 test suites passed (648/648 tests passed, +14 new tests).
    - `npm run build`: production build passed.

  - **Context & Motivation:**
    - Operator potential rank bonuses (P2..P6) were present in `data/operators/*.json -> potentialRanks[]`, but the operator detail page only exposed a numeric potential selector (P1..P6) affecting calculation formulas without any textual descriptions or unlock breakdown (Audit row 242).
  - **Implementation Details:**
    - **Component (`AkOperatorStatsPanel.vue`):**
      - Created `potentialRanksList` computed mapping `potentialRanks[]` (5 items: index 0 -> P2, index 1 -> P3, index 2 -> P4, index 3 -> P5, index 4 -> P6).
      - Ensured P1 is never labeled for index 0 (P1 is the baseline potential without enhancements).
      - Resolved description text using `resolveI18nString(rank.description, locale)` with English fallback.
      - Integrated with `props.potential` selector: ranks with `level <= props.potential` are visually highlighted as active (`.ak-operator-stats-panel__potential-item--active` with amber accent and green "Active" badge); higher ranks are dimmed as locked (`.ak-operator-stats-panel__potential-item--locked` with dashed border and "Locked" status).
      - Added `AkTranslationBadge` for machine-translated, pending, or stale descriptions (e.g. for CN-only operators).
      - Implemented empty state guard: if `potentialRanks` is empty/undefined (e.g. Conviction `char_159_peacok`, Luo Xiaohei `char_4067_lolxh`), the entire card is omitted via `v-if`.
      - Styled in Ember Editorial design system using BEM, CSS custom properties, and responsive grid layout (1 column on mobile, 2 columns on tablet, 5 columns on desktop).
    - **Localization (`i18n/locales/en.json`):**
      - Added keys under `operators.detail.stats`: `potentialBreakdownTitle`, `potentialBreakdownTag`, `potentialUnlocked`, `potentialLocked`.
    - **Documentation (`docs/operator-wiki-audit.md`):**
      - Updated row 242 to mark potential rank breakdown as implemented.
  - **Quality Gates & Testing:**
    - `npm run i18n:check`: passed (632 valid keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed (0 TypeScript errors).
    - `npm test`: all 84 test suites passed (634/634 tests passed, +4 tests in `AkOperatorStatsPanel.test.ts`).
    - `npm run data:validate`: passed (0 integrity issues).
    - `npm run build`: production build passed.

- **Self-Checking Vue Runtime Patch (`fix/vue-patch-selfcheck`):**
  - **Context & Defect Analysis:**
    - `scripts/patch-vue.mjs` previously treated "files already patched" and "no pattern matched" identically, exiting with code 0 in both cases. If upstream Vue modified its syntax or variable names, the null-guard would silently fail to apply without raising an alarm.
    - `tests/unit/scripts/patch-vue.test.ts` only verified regular expressions against hardcoded string literals rather than inspecting actual installed files in `node_modules/@vue/runtime-core/dist`.
    - `scripts/patch-vue.mjs` was excluded from linting via `eslint.config.mjs` `ignores`.
  - **Implementation Details:**
    - **Self-checking Patch Logic (`scripts/patch-vue.mjs`):**
      - Differentiated four outcomes: `skipped` (no job handling indicator), `already_patched` (guard present, no unpatched patterns), `patched` (unpatched pattern replaced with guard), and `error` (job indicator present, but neither matching unpatched pattern nor guard found).
      - Added non-zero exit code (`process.exit(1)`) with descriptive file names and missing pattern diagnostics upon errors.
      - Supported custom target paths via CLI arguments and optional `--check` mode for read-only validation.
      - Exported pure utility functions (`patchContent`, `patchFile`, `runPatch`, `hasGuard`, `hasUnpatched`, `hasJobIndicator`, `PATTERNS`).
    - **Linter Integration (`eslint.config.mjs`):**
      - Removed `scripts/patch-vue.mjs` from ESLint `ignores`. Scoped `@typescript-eslint` rules to `ts/tsx/vue` and enabled `no-console: 'off'` specifically for `scripts/patch-vue.mjs`.
    - **Comprehensive Unit & Integration Tests (`tests/unit/scripts/patch-vue.test.ts`):**
      - Retained isolated regex checks on literals.
      - Added lifecycle tests for `patchContent` covering `skipped`, `already_patched`, `patched`, and `error` states.
      - Added live verification against physical installed Vue distributions (`runtime-core.esm-bundler.js`, `runtime-core.cjs.js`, `runtime-core.cjs.prod.js`), asserting guards are strictly present and unpatched patterns are absent.
  - **Quality Gates & Verification:**
    - `npm run i18n:check`: passed (628 keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: all 84 test suites passed (630/630 tests passed).
    - `npm run data:validate`: passed (0 integrity issues).
    - `npm run build`: production build passed.

- **Operator Panels Followup & Bugfixes (`fix/operator-panels-followup`):**
  - **Context & Defect Analysis:**
    - Resolved three independent issues identified during review of Tasks 4 and 6:
      1. `AkOperatorTalentsPanel.vue` used `<AkTranslationBadge>` without importing it, causing `[Vue warn]: Failed to resolve component` and emitting invalid HTML tags for CN-only operators.
      2. `AkOperatorStatsPanel.vue` and `upgradeCosts.ts` relied on a hardcoded `DEFAULT_EVOLVE_GOLD_COST` fallback table instead of reading directly from `data/constants.json -> evolveGoldCost`.
      3. Skin gallery cards in `AkOperatorSkinsPanel.vue` loaded full-resolution original art files (400–900 KB) because `resolveAsset` ignored `options.thumbnail` for skin assets.
  - **Implementation Details:**
    - **Fix 1 (`AkOperatorTalentsPanel.vue`):** Added explicit import `import AkTranslationBadge from '~/components/ui/AkTranslationBadge.vue'`. Added unit test `tests/unit/components/operators/AkOperatorTalentsPanel.test.ts` mounting `char_4217_makoto` to verify no unparsed custom tags exist and translation badge renders with class `.ak-translation-badge`.
    - **Fix 2 (`upgradeCosts.ts` & `AkOperatorStatsPanel.vue`):** Removed `DEFAULT_EVOLVE_GOLD_COST` literal table from `shared/utils/upgradeCosts.ts`. Made `evolveGoldCostMap: Record<string, number[]>` a required second argument in `getOperatorPromotionCosts`. Updated `AkOperatorStatsPanel.vue` to import `rawConstantsData from '~/../data/constants.json'` and pass `rawConstantsData.evolveGoldCost`. Added guard test in `tests/unit/shared/upgradeCosts.test.ts` verifying no silent hardcoded defaults exist.
    - **Fix 3 (`resolveAsset.ts` & `AkOperatorSkinsPanel.vue`):**
      - In `shared/utils/resolveAsset.ts`: when `kind === 'art'`, `skinBaseId` is present, and `options.thumbnail: true` is requested, prioritized lightweight `/portrait/{id}.png` CDN URLs before full `/skin/{id}b.png` art.
      - In `AkOperatorSkinsPanel.vue`: passed `{ variant: skin.skinId, thumbnail: true }` in `getSkinPreviewUrl` and error fallback handler. Modal `AkArtViewer.vue` continues requesting full-resolution art without thumbnail flag.
      - Portrait availability: 1,356 of 1,359 skins (99.8%) have CDN portraits; fallback handles the remaining 3 unreleased CN outfits without error.
      - Verified CDN payload reduction: Texas winter skin dropped from 473.7 KB to 113.0 KB (4.2x reduction); SilverAsh winter skin dropped from 906.3 KB to 135.1 KB (6.7x reduction).
      - Added unit test in `tests/unit/shared/resolveAsset.test.ts` and updated `tests/unit/components/operators/AkOperatorSkinsPanel.test.ts`.
  - **Quality Gates & Verification:**
    - `npm run i18n:check`: passed (628 keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: all 84 test suites passed (622/622 tests passed).
    - `npm run data:validate`: passed (434 operators, 1,359 skins, 73 ranges, 0 errors).
    - `npm run build`: production build passed.

- **Fix Vue 3.5 Runtime TypeError (`fix/transition-job-flags-null`):**
  - **Context & Defect Analysis:**
    - User encountered a runtime error overlay popup in Firefox: `TypeError: can't access property "flags", instance.job is null`.
    - Root cause analysis in Vue 3.5 scheduler / BaseTransition / HMR:
      - In Vue 3.5, `instance.job.flags! & 8` (`SchedulerJobFlags.DISPOSED`) was introduced in `BaseTransition.ts` (line 1423) and `hmr.ts` (lines 509 & 541).
      - The non-null assertion `!` in TypeScript compiled to unchecked property access `instance.job.flags & 8` in JavaScript.
      - In `AkOperatorHero.vue`, `<Transition name="ak-hero-crossfade" mode="out-in">` triggered `afterLeave` synchronously or during unmount/variant changes while `instance.job` was null.
      - During Vite HMR with asynchronous/Suspense components (such as `[id].vue`), `record.instances` can also contain instances whose `instance.job` is null.
  - **Implementation Details:**
    - **`AkOperatorHero.vue`:**
      - Removed problematic `mode="out-in"` from `<Transition name="ak-hero-crossfade">`, preventing Vue from entering the flawed `leavingHooks.afterLeave` scheduler check.
      - Added `position: absolute` on `.ak-hero-crossfade-leave-active` to ensure seamless in-place crossfade without layout jumps.
    - **Vue Patch Script (`scripts/patch-vue.mjs`):**
      - Created an idempotent patch script that replaces un-guarded `!(instance.job.flags & 8)` and `!(n.job.flags & 8)` with null-guarded checks `(instance.job && !(instance.job.flags & 8))` across all `@vue/*` and `vue` distributions in `node_modules`.
      - Added to `postinstall` in `package.json` (`node scripts/patch-vue.mjs && nuxt prepare`) to ensure both local dev and production builds are completely immune to this Vue 3.5 bug.
    - **Unit Tests:**
      - Added `tests/unit/scripts/patch-vue.test.ts` to verify regex matching and idempotency.
  - **Quality Gates & Verification:**
    - `npm run i18n:check`: passed (628 keys).
    - `npm run lint`: passed (ESLint & Stylelint clean).
    - `npm run typecheck`: passed.
    - `npm test`: all 83 test suites passed (619 tests).
    - `npm run build`: production build passed.

- **Operator Promotion Costs & Base Skill Levels 1–7 (`feat/operator-upgrade-costs`):**
  - **Context & Motivation:**
    - In accordance with P1.4 and P1.5 from `docs/operator-wiki-audit.md`, operator promotion costs (`phases[].evolveCost` + LMD from `constants.json -> evolveGoldCost`) and common skill levels 1–7 training costs (`allSkillLvlup[]`) were missing from the UI.
    - User also reported a defect where skin preview images were blank/dark in `AkOperatorSkinsPanel.vue` cards despite full artwork loading in `AkArtViewer.vue`.
  - **Implementation Details:**
    - **Skin Thumbnail Loading Fix:**
      - Root cause: `AkOperatorSkinsPanel.vue` requested `{ thumbnail: true }` from `resolveAsset('art', ...)`. In `resolveAsset.ts`, `thumbnail: true` and `hero: true` prepended `/art/thumbs/...` and `Migetsu/arkcalc-assets/thumbs/...`, neither of which exist for skins (pre-rendered webp assets only exist for base operators). As a result, browser 404'd and secondary static mirror was not reached.
      - Removed nonexistent local thumbnail/hero paths for skin variants in `shared/utils/resolveAsset.ts`, ensuring direct resolution to `PRIMARY_CDN_BASE` full art WebP/PNG.
      - Updated `AkOperatorSkinsPanel.vue` to drop `thumbnail: true` and added an iterative candidate error fallback loop cycling through mirrors.
    - **Core Calculation Helper (`shared/utils/upgradeCosts.ts`):**
      - Created pure, typed functions `getOperatorPromotionCosts` and `getBaseSkillUpgradeSummary`.
      - Strict rarity handling:
        - 6★ (`char_172_svrash`): E1 = 3 items + 30,000 LMD, E2 = 3 items + 180,000 LMD.
        - 5★ (`char_002_amiya`): E1 = 3 items + 20,000 LMD, E2 = 3 items + 120,000 LMD.
        - 3★ (`char_123_fang`): E1 = 0 items + 10,000 LMD, E2 is strictly absent (does not exist).
        - 1★-2★ (`char_500_noirc`, `char_285_medic2`): neither E1 nor E2 rendered (empty array).
      - `DEFAULT_EVOLVE_GOLD_COST` validated against `data/constants.json -> evolveGoldCost`.
    - **UI Integration:**
      - **Promotion Costs in `AkOperatorStatsPanel.vue`:** Added dedicated `Promotion Costs` card displaying cards for E1 and E2 with LMD (`AkItemIcon` with formatted currency) and promotion materials (`AkItemIcon`). Correctly handles 3★ with "No extra materials required" label.
      - **Base Skill Levels 1–7 in `AkOperatorSkillsPanel.vue`:** Added `Base Skill Levels (1 → 7)` section showing total required materials banner and responsive step-by-step grid covering all 6 transitions (`Lv 1 → Lv 2` to `Lv 6 → Lv 7`) with unlock requirements (`Req: E0/E1 Lv 1`).
      - **Prop propagation in `[id].vue`:** Passed `operator.allSkillLvlup` into `AkOperatorSkillsPanel`.
    - **Localization (`i18n/locales/en.json`):**
      - Added keys under `operators.detail.stats` (`promotionTitle`, `promotionTag`, `elite1`, `elite2`, `noExtraMaterials`, `lmd`) and `operators.detail.skills` (`baseTrainingTitle`, `baseTrainingTag`, `baseTrainingDesc`, `baseTotalTitle`, `levelTransition`, `unlockReq`).
  - **Quality Gates & Verification:**
    - `i18n:check`: 628 keys verified.
    - `lint`: 0 errors across ESLint and Stylelint.
    - `typecheck`: 0 errors.
    - `test`: 82 suites passed, 616/616 tests passed.
    - `build`: Full client and Nitro server production build succeeded in 1m 11s.
    - Closes P1.4 and P1.5 in `docs/operator-wiki-audit.md`.

- **Operator Attack Range Visualization (`feat/operator-range-ui`):**
  - **Context & Motivation:**
    - Operator attack range data (73 ranges) was collected in `data/ranges.json`, and range IDs existed in `phases[].rangeId` and `skills[].levels[].rangeId`, but the UI did not expose attack ranges anywhere (P1.1 and P1.2 in `docs/operator-wiki-audit.md`).
    - Implemented a reusable tactical attack range grid UI component (`AkRangeGrid.vue`), a lazy-loading composable (`useOperatorRanges.ts`), and integrated attack range visualization into `AkOperatorStatsPanel.vue` and `AkOperatorSkillsPanel.vue`.
  - **Implementation Details:**
    - **Composable (`app/composables/useOperatorRanges.ts`):**
      - Asynchronously imports `data/ranges.json` into an in-memory cache Map (`loadRangesMap`), isolating the 74.3 kB dataset into a separate lazy chunk (`ranges-*.mjs`) so initial page load remains lean.
      - Exports `fetchRange(rangeId)`, `fetchRanges(rangeIds)`, `useRange(rangeId)`, and `useOperatorRanges(rangeIds)`.
    - **UI Component (`app/components/ui/AkRangeGrid.vue`):**
      - Built using Ember Editorial design tokens (BEM, SCSS scoped, mobile-first 360px+).
      - Renders CSS grid based on `matrix` (`rows` × `cols`) with square tactical cells (sizes `sm`: 18px, `md`: 26px, `lg`: 34px).
      - Dedicated operator anchor marker via self-contained SVG tactical reticle with high contrast highlight.
      - Edge case handling:
        - Besieger sniper dead zone (`'4-3'`, where operator anchor `matrix[2][0] === 0`): operator reticle remains prominently visible with dashed ember border and hatched styling.
        - Extreme 1x1 melee range (`'0-1'`).
        - Asymmetric/backwards reach (`'b-1'`).
        - Standard 3x3 splash caster (`'3-6'`).
      - Support for `variant="modified"` (Ember accent and "Skill Modified Range" badge) and `variant="inherited"` ("Inherited from Operator" badge).
      - Interactive tooltip / title on each cell and optional legend.
      - Registered in component showcase `app/pages/_ui.vue` (UI // 13).
    - **Stats Panel Integration (`AkOperatorStatsPanel.vue`):**
      - Added dedicated "Attack Range" tactical card with `AkRangeGrid` (`size="md"`).
      - Dynamically and reactively updates when switching elite phase (`E0 / E1 / E2`).
    - **Skills Panel Integration (`AkOperatorSkillsPanel.vue`):**
      - Accepts `defaultRangeId` prop (derived from active operator elite phase in `[id].vue`).
      - For each skill: renders `AkRangeGrid` (`size="sm"`).
      - Displays `variant="modified"` when the skill specifies a custom `rangeId` (e.g. Amiya S3 `'3-4'`).
      - Displays `variant="inherited"` when `rangeId === null`.
    - **Localization (`i18n/locales/en.json`):**
      - Added keys under `operators.detail.range` and numeric SP types `1`, `2`, `4` under `operators.detail.skills.spTypes`.
  - **Quality Gates & Testing:**
    - `i18n:check`: 616 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 81 suites passed, 602/602 tests passed (including 7 component tests for `AkRangeGrid`, 5 tests for `useOperatorRanges`, and integration tests in stats and skills panels).
    - `build`: Production build succeeded, verifying `ranges-*.mjs` lazy chunk generation.
    - Closes P1.1 and P1.2 in `docs/operator-wiki-audit.md`.

- **Fix Art Viewer Cosmetic Outfit Suffix Ingestion (`fix/art-viewer-skin-variants`):**
  - **Issue & Root Cause:**
    - An obsolete heuristic in `AkArtViewer.vue` (`endsWith('#1') || endsWith('#2')`) would drop 166 cosmetic outfits across 142 operators (e.g. `char_134_ifrit@summer#1`, `char_010_chen@nian#2`), mistaking them for default evolution phases.
  - **Fix & Implementation:**
    - Updated `AkArtViewer.vue` to strictly check `!skin.isDefault` (the canonical domain indicator, consistent with `AkOperatorSkinsPanel.vue`) and sort cosmetic skins via `sortOperatorSkins()`.
    - Added canonical default skin identifier mapping (`char_xxx#1` -> `e0`, `char_xxx#2` -> `e2`) in `currentStage` when `activeStage` receives default skin IDs.
    - Verified `scripts/data/build-skins.ts:232`: confirmed `skinId.endsWith('#2')` is strictly guarded inside `if (isDefault)` (i.e. `!skinId.includes('@')`), so it only distinguishes between default E2 and default E0/E1 without touching cosmetic outfits.
    - Added regression tests in `tests/unit/components/operators/AkArtViewer.test.ts` covering `#1` outfits (Ifrit), `#2` outfits (Ch'en), and invariant total variant counts across operators (1 + (1 if E2) + cosmetic count). Confirmed tests fail if suffix filter is reinstated.
  - **Verification:**
    - Verified on real dataset: all 526 cosmetic outfits across 432 operators are retained in `availableVariants`.
    - For `char_134_ifrit`, all 5 variants (`e0`, `e2`, `char_134_ifrit@kfc#1`, `char_134_ifrit@rilakkuma#1`, `char_134_ifrit@summer#1`) are present.
    - All quality gates passed: `i18n:check`, `lint`, `typecheck`, `test` (588/588 passed across 79 suites), `build`.

- **Operator Skins Gallery & Multi-Variant Art Viewer (`feat/operator-skins-ui`):**
  - **Context & Motivation:**
    - Operator skins data (1,359 entries) was gathered in `data/skins.json`, but the UI did not expose skins: `AkArtViewer.vue` and `AkOperatorHero.vue` were hardcoded to only `e0` and `e2`.
    - Implemented a dedicated "Outfits" tab on the operator page (`AkOperatorSkinsPanel.vue`), updated the full-resolution artwork modal (`AkArtViewer.vue`) to support all cosmetic outfits and evolution phases, and enabled skin selection in `AkOperatorHero.vue`.
  - **Implementation Details:**
    - **Asset Resolution (`shared/utils/resolveAsset.ts`):**
      - Supported skin variant syntax (both default `#1`/`#2` phases and cosmetic `@brand#...` IDs).
      - Added support for `options.hero` (`/art/hero/*.webp`) and `options.thumbnail` (`/art/thumbs/*.webp`) across all skin variants.
    - **Skin Utilities (`shared/utils/skin.ts`):**
      - `formatSkinPriceStatus(status)`: Honest labels `Base`, `Free`, `—` (zero numeric guesswork).
      - `sortOperatorSkins()`: Consistent sorting with canonical defaults (`#1`, `#2`) first, followed by cosmetic outfits.
      - `filterOperatorSkins()`: Filtering helpers for default or CN-only skins.
    - **Composable (`app/composables/useOperatorSkins.ts`):**
      - Implemented lazy-loaded chunk fetcher `fetchOperatorSkins(charId)` with in-memory caching to avoid bloating the initial page bundle.
      - Provided reactive SSR-safe composable `useOperatorSkins(charId)`.
    - **Skins Gallery Component (`app/components/operators/AkOperatorSkinsPanel.vue`):**
      - Responsive grid in Ember Editorial theme, card layout with 480px WebP thumbnails and lazy loading.
      - Honest tactical badges: `Base`, `Free`, `—` (no numeric OP prices), `CN ONLY` for CN-exclusive skins, and `AkTranslationBadge` for pending strings.
      - Metadata: Brand name, skin title, drawerList (artists), dialogue/quote, acquisition method.
      - "Inspect Artwork" button emitting `@inspect(skinId)`.
      - Empty state via `AkEmptyState`.
    - **Multi-Variant Art Viewer (`app/components/operators/AkArtViewer.vue`):**
      - Extended to accept `skins?: Skin[]` prop.
      - Dynamically computes available variants (`e0`, `e2`, plus all cosmetic skins).
      - Cyclic navigation (`‹`, `›` buttons and `ArrowLeft` / `ArrowRight` keyboard shortcuts).
      - Bottom thumbnail switcher with horizontal scroll.
      - Dynamic stage badge reflecting the active skin's name.
    - **Hero Art Integration (`app/components/operators/AkOperatorHero.vue` & `app/pages/operators/[id].vue`):**
      - Relaxed `modelValueArt` type to string to support skin variant selection.
      - Resolves 1280px hero WebP artwork with crossfade transition.
      - Added `'skins'` tab ("Outfits") in operator detail tabs.
    - **Localization (`i18n/locales/en.json`):**
      - Added keys under `operators.detail.skins` (title, count, inspect button, empty state, badges).
  - **Quality Gates & Testing:**
    - `i18n:check`: 602 keys verified.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 79 test files passed, 585/585 tests passed (12 new tests in `tests/unit/shared/skin.test.ts`, 5 new tests in `tests/unit/components/operators/AkOperatorSkinsPanel.test.ts`, and updated `AkArtViewer.test.ts`).
    - Zero image files committed to git. Zero numeric skin prices rendered.

- **Operator Wiki Completeness Audit (`docs/operator-wiki-audit`):**
  - **Context & Motivation:**
    - Performed a thorough audit of operator data completeness across `data/operators/*.json`, `data/ranges.json`, `data/skins.json`, `data/constants.json`, `data/recruit.json`, `data/banners.json`, and raw cache (`handbook_info_table.json`, `building_data.json`).
    - Evaluated `app/pages/operators/[id].vue` and all 7 subcomponents (`AkOperatorHero`, `AkArtViewer`, `AkOperatorStatsPanel`, `AkOperatorSkillsPanel`, `AkOperatorTalentsPanel`, `AkOperatorModulesPanel`, `AkOperatorInfoPanel`).
  - **Key Audit Findings:**
    - Analyzed 91 distinct fields/data entities: 38 (41.8%) are currently rendered, while 53 (58.2%) are not exposed in UI.
    - Artworks: Only `E0/E1` and `E2` are shown. All 1,359 skins from `data/skins.json` are absent from UI.
    - Ranges: 0 attack range visualization exists anywhere in UI despite `data/ranges.json` containing 73 normalized matrices.
    - Materials: Elite promotion costs (`phases[].evolveCost`) and base skill upgrade costs (`allSkillLvlup[]`) are omitted.
    - Potentials: Potential rank upgrade descriptions (`potentialRanks[]`) are omitted (only a numeric 1..6 slider exists).
    - Unused raw caches: `handbook_info_table.json` contains full operator dossiers (birthday, height, race, birth place, combat experience, infection status) and 4 archive stories + clinical analysis; `building_data.json` contains full RIIC base skills.
  - **Deliverable:**
    - Created comprehensive audit specification in `docs/operator-wiki-audit.md` with full disparity matrix and actionable P1 / P2 / P3 roadmap.
  - **Quality Gates:**
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 0 errors.
    - `test`: 543/543 passed across 76 suites.
    - `git diff --name-only`: modified strictly files in `docs/`.

- **Operator Skins Ingestion Pipeline (`feat/operator-skins`):**
  - **Raw Data Ingestion (`scripts/data/sources.config.ts`, `scripts/data/fetch-raw.ts`):**
    - Added `skin_table.json` to both `cn` and `en` source table configurations from `SanityGoneAK/arknights-gamedata` at commit `b5ff1ff3c389d18d8c0fcfa30735bd90f1d1ac74`.
    - Downloaded and cached `.cache/raw/cn/skin_table.json` (4.54 MB, 2410 entries) and `.cache/raw/en/skin_table.json` (4.11 MB, 2114 entries).
  - **Raw Price Investigation & Analysis:**
    - Thoroughly investigated the client gamedata tables relevant to cosmetics and shops (`skin_table.json`, `shop_client_table.json`, `activity_table.json`, `item_table.json`, `gamedata_const.json`).
    - Proved with concrete data that numeric Originite Prime price does not exist as a static column in client configuration dumps; skin store offerings are served dynamically by game server network packets (`/shop/getSkinShop`).
  - **Skin Pricing Status & Honest Verification (Task 1a):**
    - Removed heuristic pricing completely (`price` is strictly `null` for all 1359 skins, with `numeric prices: 0`).
    - Added `priceStatus` ('default' | 'free' | 'unknown') and `priceSource` (currently `null`).
    - Added a price guard test in `tests/unit/schemas/skin.test.ts` that fails validation if a skin has a numeric price without a verified non-empty `priceSource`.
    - Switched `data:skins` in `package.json` to standard `jiti scripts/data/build-skins.ts` and removed `tsx`.
  - **I18n Elimination of Chinese Text & CJK Fuse Guard (Task 1b):**
    - Fixed `resolveBrand`: prioritized official English client data (`displaySkin.skinGroupName` and `rawEnTable.brandList`), eliminating the CN overwrite bug where `时代` was returned instead of `Test Collection/II`. Verified on `char_002_amiya@epoque#4`.
    - Converted all user-facing string fields (`brandName`, `description`, `dialog`, `obtainApproach`) into `I18nStringSchema` (`{ en, zh, source, isMachineTranslation }`) via `resolveLayeredI18nString`.
    - CN-only skins with missing English text receive `en: '[Pending Translation]'` with `source: 'pending'`, preventing raw Chinese leaks into the English UI.
    - Eliminated all hardcoded Chinese string literals from `.ts` files (`build-skins.ts`, `skin.ts`).
    - Decided and documented `drawerList: string[]` preservation: artist handles are official creator pen names preserved across both CN and EN official game clients.
    - Added CJK safety fuse unit tests in `tests/unit/schemas/skin.test.ts`. Total tests increased from 553 to 558 across 76 suites.
  - **Quality Gates:**
    - `data:skins`: passed (1359 skins generated).
    - `data:validate`: passed (0 integrity issues).
    - `i18n:check`: passed (589 valid keys).
    - `lint`: passed (0 errors, 0 warnings).
    - `typecheck`: passed.
    - `test`: passed (558/558 across 76 suites).
    - `build`: passed (production bundle ready).

- **Operator Attack Ranges Dataset & Grid Normalization (`feat/operator-ranges`):**
  - **Context & Motivation:**
    - Upstream `range_table.json` was omitted from data fetching and local caches.
    - Operator data (`data/operators/*.json`) references `rangeId` across evolution phases (`phases[].rangeId`) and skill levels (`skills[].levels[].rangeId`), but had no decoded grid geometry.
    - Raw game coordinates use relative offsets from operator position `(0, 0)` that can be negative (e.g. Splash Caster `3-6` has `row: -1`; behind-attacks `b-1` has `col: -1`), requiring normalization into a 2D bounding matrix and operator `anchor`.
  - **Implementation:**
    - **Data Sources:** Added `range_table.json` to both CN and EN sources in `scripts/data/sources.config.ts`. Fetched raw tables via `npm run data:fetch` (73 records in both CN and EN).
    - **Schemas & Types:** Created `shared/schemas/range.ts` with `RangeOffsetSchema`, `RangeAnchorSchema`, `RangeTableEntrySchema`, and `RangesDictionarySchema`.
    - **Grid Normalization Core:** Created pure TS utility `shared/utils/range.ts` (`normalizeRange`, `reconstructOffsetsFromMatrix`).
      - Guaranteed bounding box always includes operator position `(0, 0)` to support dead zones (e.g. Besieger snipers `4-3`).
      - Projected relative offsets into a 0/1 bounding matrix (`rows x cols`) and 0-indexed operator `anchor`.
      - Preserved direction and original `grids` for lossless representation and spatial math.
      - Fixed JavaScript `-0` coordinate sign quirk (`col: minCol === 0 ? 0 : -minCol`).
    - **Builder Pipeline:** Created `scripts/data/build-ranges.ts` generating `data/ranges.json` with script `"data:ranges"` in `package.json`. Idempotent generation.
    - **Data Validation:** Updated `scripts/data/validate-data.ts` to check all 3,628 `rangeId` references in `data/operators/*.json` (1,251 in phases, 2,377 in skill levels, including 167 references in 17 CN-only operators). 0 unresolved references found.
    - **Testing:** Created `tests/unit/schemas/range.test.ts` covering schema parsing, single-cell ranges (`0-1`), detached single cells (`1-5`), negative column coordinates (`b-1`), negative row coordinates (`3-6`), dead-zone Besieger snipers (`4-3`), 100% roundtrip invertibility across all 73 ranges, and referential integrity across all 434 operators.
    - **Documentation:** Created comprehensive specification in `docs/data-ranges.md`.
  - **Quality Gates:**
    - `data:ranges`: 73 ranges built idempotently.
    - `data:validate`: 3,628 range references verified with 0 issues.
    - `test`: 543/543 passed across 76 suites (+9 new unit tests).
    - `typecheck`: 0 errors.
    - `lint`: 0 errors, 0 warnings.
    - `build`: production build passed.

- **Fix Operator Detail Item Icons & Skill SP Badges (`fix/operator-detail-item-icons`):**
  - **Issue:**
    - In operator skill and module upgrade requirements, material images failed to load, falling back to dark boxes displaying initials with IDs (e.g. `301` with count `6` for `30165` Rephasic Enantiomer; `PP` with count `4` for `30115` Polymerization Preparation).
    - In operator skills panel, passive skills with `spType: 8` rendered an untranslated key `OPERATORS.DETAIL.SKILLS.SPTYPES.8` alongside duplicate `[PASSIVE]` badge.
  - **Root Cause:**
    - In Arknights game assets, material sprites are named by `iconId` (e.g. `MTL_SL_DYT.png`, `MTL_SL_PP.png`, `MTL_SL_RS.png`), not by numeric `id`.
    - `ITEM_ICON_DEFAULT_MAP` in `resolveAsset.ts` only had 18 hardcoded mappings, lacking regular crafting materials and chips.
    - `AkOperatorSkillsPanel.vue` and `AkOperatorModulesPanel.vue` only bound `:item-id="item.id"` without `icon-id` or `tier`, and passed `:name="item.id"` in skills.
    - Skills panel unconditionally concatenated `operators.detail.skills.spTypes.` with numeric `spType: 8`.
  - **Fix:**
    - Populated `ITEM_ICON_DEFAULT_MAP` in `shared/utils/resolveAsset.ts` with all 114 item mappings from `data/items.json`.
    - Enhanced `AkItemIcon.vue` to automatically resolve `iconId`, `effectiveName`, and `effectiveTier` using `data/items.json` and `ITEM_ICON_DEFAULT_MAP` whenever they are omitted or equal to `itemId`.
    - Updated `AkOperatorSkillsPanel.vue` and `AkOperatorModulesPanel.vue` to explicitly bind `:icon-id`, `:name`, and `:tier` for all levelUpCost / stage upgrade items.
    - Updated `AkOperatorSkillsPanel.vue` to suppress the redundant cyan badge when `spType === 8`, and added `"8": "Passive"` to `i18n/locales/en.json`.
  - **Verification:**
    - `i18n:check`: 589 valid keys.
    - `typecheck`: 0 errors.
    - `test`: 474/474 passed across 70 test suites (added new test suite `AkOperatorSkillsPanel.test.ts`, expanded `AkItemIcon.test.ts` and `AkOperatorModulesPanel.test.ts`).
    - `lint`: 0 errors, 0 warnings.
    - `build`: production build completed successfully in 53s.
    - Captured verification screenshots on port 3001:
      - `docs/screenshots/angelina-skills-m3-fixed.png`
      - `docs/screenshots/civilight-eterna-module-stage3-fixed.png`

- **Russian Localization Removal & Community Translation Audit (`chore/remove-ru-and-audit-community-translations`):**
  - **Community Translations Audit (`MusicOnline/AK-Dataknights`, `Jetroyz`, etc.):**
    - Audited `MusicOnline/AK-Dataknights`: The repository mirrors upstream raw game data and only provides UI translations (`locales/`) and user data overrides. It does NOT maintain machine-readable English skill/talent descriptions for unreleased CN units.
    - Audited `Jetroyz` and community resources: No public structured JSON repository is maintained (translations are published as human-readable posts on Reddit/Discord). Older repositories like `Aceship/AN-EN-Tags` have been abandoned since 2021-2022.
    - Conclusion: Maintained official pipeline integrity with `[Pending Translation]` and `• PENDING` tactical badges for CN-only units rather than importing unverified or non-machine-readable sources.
  - **Russian Localization (RU) Purge:**
    - Removed `i18n/locales/ru.json`, `app/components/layout/LanguageSwitcher.vue`, and `tests/unit/components/layout/LanguageSwitcher.test.ts`.
    - Configured `@nuxtjs/i18n` in `nuxt.config.ts` for English-only (`locales: [{ code: 'en', name: 'English', language: 'en-US', file: 'en.json' }]`, `strategy: 'no_prefix'`, `defaultLocale: 'en'`, `detectBrowserLanguage: false`, removed `/ru` routes from sitemap).
    - Removed language switcher section from `app/pages/settings.vue` (reduced to 6 canonical sections) and updated `tests/unit/pages/settings.test.ts`.
    - Updated `app/components/ui/AkHeader.vue` and `app/pages/_ui.vue` to remove Russian locale selectors and path checks.
    - Updated `shared/schemas/operator.ts` (`ContentLocale = 'en' | 'zh'`), `shared/utils/operatorFilters.ts`, and `shared/utils/richText/` to remove `ru` fallback chains.
    - Updated all component locale casts (`GachaBannerCard`, `GachaCalculator`, `AkOperatorCard`, panels, operator pages).
    - Updated `scripts/check-i18n.ts` and its test `tests/unit/scripts/check-i18n.test.ts` to validate English keys (588 valid keys).
    - Updated E2E and unit tests (`tests/e2e/i18n.spec.ts`, `tests/e2e/layout-sanity.spec.ts`, `tests/e2e/audit-assets-dom.spec.ts`, `tests/e2e/operators-visual-audit.spec.ts`, `tests/unit/config/modules.test.ts`, `tests/unit/data/build-operators.test.ts`, `tests/unit/routes/dev-only-routes.test.ts`).
    - Updated project documentation: `AGENTS.md` (§6), `docs/architecture.md`, `docs/design/DESIGN.md`.
  - **Visual Verification & Screenshots (Port 3001):**
    - Removed all obsolete `*-ru.png` screenshots from `docs/screenshots/`.
    - Captured fresh verification screenshots:
      - `docs/screenshots/home-1440.png`: Clean English home interface without language switcher.
      - `docs/screenshots/operator-makoto-360.png` & `docs/screenshots/operator-makoto-360-fullpage.png`: Mobile 360px viewport on CN-only operator Makoto Yuki (`char_4217_makoto`).
      - `docs/screenshots/operator-makoto-skills-360.png`: Skills panel showing English skill names and `[Pending Translation]` with intact 360px layout.
  - **Quality Gates:**
    - `i18n:check`: 588 keys valid.
    - `typecheck`: 0 errors.
    - `test`: 468/468 passed across 69 test suites.
    - `lint`: 0 errors, 0 warnings.
    - `build`: production build completed successfully.

- **Header Navigation Sync Button Polish (`fix/header-sync-button`):**
  - **Issue:** The sync button in the top navigation rendered an orange/red 6px square (`■Sync`) colliding directly with the text without spacing, caused by missing `--radius-full` token on `.ak-header__sync-dot` and default slot wrapping without flex gap.
  - **Fix:**
    - Integrated a tactical 14x14 circular arrows SVG sync icon into `AkButton`'s `#icon` slot in both desktop header and mobile drawer (`AkHeader.vue`).
    - Leveraged `AkButton`'s native 8px gap between `#icon` and button content.
    - Added hover rotation transition (`transform: rotate(180deg)`) respecting `@include reduced-motion;`.
    - Preserved `.ak-header__sync-dot` with `display: none;` to maintain DOM element presence for existing unit tests (`AkHeader.test.ts`).
    - Verified desktop alignment on 1440px and 1024px viewports (height 36px, vertical centering matching Settings link) and drawer view on 360px viewport.
  - **Verification:**
    - `lint`: 0 errors.
    - `typecheck`: 0 errors.
    - `test`: 470/470 passed across 70 test suites (including `AkHeader.test.ts`).
    - `test:e2e` (`tests/e2e/header-align.spec.ts`): 3/3 passed on port 3001.
    - `build`: production build completed successfully.
    - Captured high-resolution screenshots: `header-1440.png`, `header-1440-ru.png`, `header-drawer-360.png`.

- **I18n Cleanup, Chinese Characters Eradication & Dead Code Removal (`chore/i18n-cleanup-and-deadcode`):**
  - **Audit & Chinese Characters Eradication (`scripts/data/i18n-layers.ts`, `data/operators/`):**
    - Audited all `.en` localized strings: found 736 instances of raw Chinese text across 27 unreleased CN operators and 3rd/4th modules caused by layer 5 falling back to raw Chinese text.
    - Updated `scripts/data/i18n-layers.ts` layer 5 fallback: missing translations now return `en: '[Pending Translation]'` with `source: 'pending'`, strictly eradicating Chinese text from the English field.
    - Updated `scripts/data/build-operators.ts`: included `tracker.sources.pending` in build reporting and `data/i18n/report.json`.
    - Regenerated dataset via `npm run data:build`: verified exactly **0** Chinese characters remain in any `.en` field across all 434 operator files and `data/operators-index.json`.
    - Added permanent regression test `tests/unit/data/en-no-chinese.test.ts`.
  - **I18n Pipeline & Schema Support (`shared/schemas/operator.ts`, `scripts/data/`):**
    - Extended `I18nSourceSchema` to include `'pending'`.
    - Added `isPendingTranslation(text: I18nInput | string | undefined | null): boolean` pure helper.
    - Updated `scripts/data/validate-translation.ts`: accepted `[Pending Translation]` as a valid placeholder.
    - Updated `scripts/data/translate-missing.ts`: detected untranslated strings with `source: 'zh'` or `'pending'` or `[Pending Translation]`.
  - **UI & Design Polish (`app/components/ui/`, `app/components/operators/`, `app/pages/_ui.vue`):**
    - Updated `AkTranslationBadge.vue` to render `• PENDING` with tactical danger outline (`rgb(235 87 87 / 40%)`) and tooltip.
    - Added localized tooltip messages in `i18n/locales/en.json` and `ru.json` (`operators.detail.pendingTranslation`).
    - Updated `AkOperatorInfoPanel.vue`: added `AkTranslationBadge` to `itemUsage` and `itemDesc`, with italicized muted text for pending entries.
    - Updated `AkOperatorSkillsPanel.vue`, `AkOperatorTalentsPanel.vue`, and `AkOperatorModulesPanel.vue`: added translation badges and styling for pending descriptions and names.
    - Updated `AkRichText.vue`: added `.ak-rich-text--pending` styling for `[Pending Translation]`.
    - Showcased PENDING badge in `app/pages/_ui.vue`.
  - **Dead Code & Mockups Cleanup:**
    - Archived 11 static HTML mockups in `docs/design/mockups/*.html` to `docs/archive/mockups/`.
    - Removed unused/dead scripts: `scripts/data/mirror-assets.ts`, `scripts/data/process-translations.ts`, `scripts/data/verify-new-assets.ts`.
    - Removed `"data:mirror-assets"` script from `package.json`.
  - **Testing & Verification:**
    - `i18n:check`, `typecheck`, `test` (470/470 passed across 70 suites), `lint` (0 errors), and `build` (complete production build) all 100% green.
    - Captured 4 high-resolution Playwright screenshots on port 3001 and copied to artifacts.

- **Official CN Game Data Migration to SanityGoneAK & Decommissioning of Kengxxiao (`feat/migrate-cn-source`):**
  - **Data Source Unification (`scripts/data/sources.config.ts`):**
    - Pinned CN source to `SanityGoneAK/arknights-gamedata`, branch `main`, commit `b5ff1ff3c389d18d8c0fcfa30735bd90f1d1ac74`, locale `cn`.
    - Both Global (EN) and China (CN) are now unified under `SanityGoneAK/arknights-gamedata`, eliminating upstream drift, dual-source maintenance, and dependency on frozen Kengxxiao repository.
    - Updated `RawDataSourceConfig` type to include `'cn'`.
  - **Build Pipeline Alignment (`scripts/data/`):**
    - Updated `build-constants.ts`, `build-items.ts`, `build-recipes.ts` to accept `RawDataSourceConfig['locale']` (including `'cn'`).
    - Updated `build-recruit.ts` to resolve `gacha_table.json` dynamically via `DATA_SOURCES_CONFIG.sources.cn.locale` and `en.locale`.
    - Re-fetched and regenerated all data (`npm run data:fetch -- --source=cn`, `npm run data:build`, `npm run data:constants`, `npm run data:items`, `npm run data:recipes`, `npm run data:recruit`, `npm run data:stages`).
    - Verified operator Clement (`char_4231_clemnt`) S3 projectile lifetime received fresh upstream balance update (5s -> 3.5s).
    - Preserved 100% of operators (434) and items (848), with zero missing mappings between EN and CN.
  - **Testing & Verification:**
    - Added unit test suite `tests/unit/scripts/sources-config.test.ts` checking upstream repo parity, canonical locales (`en`, `cn`), and URL helpers.
    - Updated `tests/unit/data/raw-schemas.test.ts` URL assertions.
    - Ran `data:validate`: 434 operators, 76 recipes, 848 items, 318 recruit pool — 0 integrity issues.
    - Ran `i18n:check`: en.json and ru.json keys identical.
    - Ran `typecheck`, `test` (467/467 passed across 69 suites), `lint` (0 errors), `build` (production bundle complete in 1m 35s).
  - **Documentation (`docs/data-sources.md`, `docs/data-source-probe.md`):**
    - Updated source tables and declared formal deprecation/decommissioning of Kengxxiao.
    - Added "Conclusion / Migration Done" block in `docs/data-source-probe.md`.
  - **Schema & Math Engine (`shared/schemas/banner.ts`, `shared/utils/gacha/index.ts`):**
    - Extended `GachaBannerSchema` with optional `rateUpShareMode` (`'single' | 'equal_split' | 'manual'`) and `rateUpShare` (`0..1`).
    - Implemented `getTargetRateUpShare(banner: GachaBanner): number | null`:
      - `manual`: uses `banner.rateUpShare` directly, or returns `null` when omitted.
      - `single`: uses `banner.rateUpShare ?? DEFAULT_RATE_UP_SHARES[banner.type]`.
      - `equal_split` (default): for `joint_operation`, featured pool is 1.0 (100% of 6★ are rate-up) divided equally by `rateUp6.length` (0.25 for 4 operators); for standard/limited banners, pool share (0.5 or 0.7) is divided equally by `rateUp6.length` (e.g. 0.35 for 2 limited operators); returns `null` if `rateUp6` is empty.
    - Updated `calculateRateUpProbability(pulls, bannerType, targetRateUpShare?)` and `getProbabilityMilestones`:
      - Third parameter is optional for full backward compatibility.
      - Returns `0` when `targetRateUpShare === null` (evaluation unavailable).
      - Correctly accounts for pity accumulation and 300 spark guarantee.
  - **Component & Page Polish (`app/components/gacha/GachaCalculator.vue`, `app/components/gacha/GachaBannerCard.vue`, `app/pages/gacha.vue`):**
    - Added target 6★ operator dropdown selector in `GachaCalculator.vue` with responsive styling and design tokens.
    - Added dynamic probability label reflecting chosen target: `"Вероятность для <Имя>"` / `"Probability for <Name>"`.
    - Handled `banner: null` state by hiding misleading percentages and showing placeholder (`—`) and helper hint.
    - Handled `share === null` state with explicit `"Оценка недоступна для этого баннера"` / `"Estimate unavailable for this banner"`.
    - Integrated banner selection via click on banner cards with visual active highlight (`--selected`) in `gacha.vue`.
  - **Localization (`i18n/locales/en.json`, `i18n/locales/ru.json`):**
    - Added keys: `targetLabel`, `targetPlaceholder`, `unavailable`, `selectTargetHint`, `probabilityTarget`.
  - **Test Suite & Verification:**
    - `tests/unit/shared/gacha.test.ts`: Added tests covering all branches of `getTargetRateUpShare` and `calculateRateUpProbability` / milestones.
    - `tests/unit/components/gacha/GachaCalculator.test.ts`: Added tests for `banner: null`, target operator name in label, unavailable status, and target switching.
    - Verified: `i18n:check` passed, `typecheck` passed, `test` (462/462 passed across 68 suites), `lint` passed (0 errors, 0 warnings), `build` passed, Playwright `layout-sanity` passed on 360px–1920px (zero horizontal overflow, no raw i18n keys).

  - **Shared Math Engine (`shared/utils/gacha/index.ts`):**
    - Corrected joint currency conversion in `calculateTotalPulls`: `pullsFromCurrency = Math.floor((orundum + originitePrime * 180) / 600)`.
    - Solved remainder loss bug where fractions like 420 Orundum + 1 OP (600 eq.) or 300 Orundum + 2 OP (660 eq.) failed to yield a pull.
    - Added JSDoc detailing roll conversion ratios and remainder rules.
  - **Component Verification (`app/components/gacha/GachaCalculator.vue`):**
    - Confirmed single source of truth via `calculateTotalPulls` without any duplicate formula in UI.
    - Stepper step 600 preserved for Orundum.
  - **Test Coverage:**
    - `tests/unit/shared/gacha.test.ts`: Added 11 test cases covering exact currency addition, zero-treasury, OP only, single/ten permits, remainder discard.
    - `tests/unit/components/gacha/GachaCalculator.test.ts`: Added Fill from Depot test cases for 420 Orundum + 1 OP = 1 pull and 0 Orundum + 4 OP = 1 pull.
  - **Verification:** `typecheck`, `test` (447/447 passed across 68 suites), `lint` all 100% green.

- **Official EN Game Data Migration to SanityGoneAK & Appellation Hardening (`feat/en-source-migration-sanitygone`):**
  - **Data Source & Priority Chain (`scripts/data/sources.config.ts`, `scripts/data/i18n-layers.ts`, `scripts/data/build-operators.ts`):**
    - Pinned official EN source to `SanityGoneAK/arknights-gamedata`, branch `main`, commit `b5ff1ff3c389d18d8c0fcfa30735bd90f1d1ac74`, locale `en`.
    - Enforced strict priority chain: `official EN client data > arknights.wiki.gg (for CN-only) > validated appellation (last resort) > machine > zh`.
    - Hardened `appellation` validation with `VALID_APPELLATION_REGEX` (`/^[\x20-\x7E\u00C0-\u024F]+$/`) and `HAS_LATIN_LETTER_REGEX` (`/[A-Za-z]/`), trimming strings and rejecting all Cyrillic subtitles (`Снегурочка`, `Ботани`, `Укусик`, `Вий`, `Веточки`, `Гум`, `Зима`, `Роса`, `Позёмка`).
  - **Pruning Obsolete Machine Translations (`data/i18n/machine/`):**
    - Purged 190 skill entries (now 0, all official).
    - Purged 58 talent entries (only 4 remain for CN-only `char_4218_aigis`).
    - Purged 74 module entries (only 10 remain for unreleased CN-only 3rd/4th modules).
    - All 36 Global operators previously lacking official EN data now have 100% official EN names, skills, talents, and modules.
    - Official string coverage rose to 30,053 strings (96.07%), while machine translations dropped to 14 strings (0.04%).
  - **Regression Test Suite (`tests/unit/data/en-migration-regression.test.ts`):**
    - Added 7 unit tests covering official EN resolution for Snegurochka, Botani, Ukusik, Sakiko Togawa (not "Togawa Sakiko" and not machine), and Viy (not Cyrillic).
    - Verified entire `data/operators-index.json` (434 operators) contains zero Cyrillic characters in `name.en`.
    - Verified regex validation and rejection rules for `appellation`.
  - **Verification:**
    - `data:validate`: 434 operators, 76 recipes, 848 items, 318 recruit pool — 0 integrity issues.
    - `i18n:check`: identical keys, clean compilation.
    - `lint`: 0 errors, 0 warnings.
    - `typecheck`: 100% clean.
    - `test`: 444/444 passed across 68 test files.
    - `build`: production bundle compiled in 1m 15s.

- **Recruitment Matrix (RCR-03) & 5 UI Polish Fixes (`feat/recruit-and-ui-polish`):**
  - **5 UI Visual Defects Fixed:**
    1. _`MEDIC / MEDIC` duplicate:_ In `scripts/data/build-operators.ts`, mapped `physician` subclass $\to$ `'Single-target Medic'`, updated operator details and index JSONs (Kal'tsit now displays `6★ / MEDIC / SINGLE-TARGET MEDIC / RHODES ISLAND`).
    2. _LMD `450000` truncation on `/depot` (`360px`):_ Added `wide` prop to `AkStepper.vue` (`width: 92px; padding: 6px 8px`), applied to LMD, Orundum, and Originite Prime steppers on `/depot`.
    3. _`Direct drops only` button overflow on `/farming` (`360px`):_ Added `size="sm"` prop to `AkSegmented.vue` (`padding: 8px 6px; font-size: 12px; flex: 1 1 50%; min-width: 0`), perfectly fitting the mobile switch.
    4. _Gacha filters & calculator mobile:_ Fixed `.gacha-page__filter-btn--active` to use `var(--color-accent-primary)` and `var(--color-text-inverse)`. Removed mobile column wrapping on stepper so treasury items stay in a clean single row with `flex-shrink: 0` stepper on the right.
    5. _SyncAccountModal mobile:_ Tightened padding, margins, and font sizes on $\le 480$px in `SyncAccountModal.vue` and `AkModal.vue`, keeping `YOSTAR ACCOUNT EMAIL`, `SEND CODE`, and `6-DIGIT VERIFICATION CODE` entirely on screen without vertical scrolling.
  - **Recruitment Data & Calculator Engine (`RCR-03`):**
    - `scripts/data/build-recruit.ts` $\to$ `data/recruit.json`: Parsed `recruitDetail` for CN (`160` operators) and Global (`158` operators) with `29` canonical tags across 4 groups (Qualification, Position, Class, Affix).
    - `shared/schemas/recruit.ts`: Zod schemas and TypeScript types for tags, operators, pools, and combination results.
    - `shared/utils/recruit/calculateRecruit.ts`: Pure combination engine generating 1-, 2-, and 3-tag combinations, enforcing 6★ `Top Operator` requirement, 1★ Robot threshold, and guarantee tier evaluation (`6_star`, `5_star`, `4_star`, `robot`, `starter`, `3_star_plus`).
    - `tests/unit/shared/recruit/calculateRecruit.test.ts`: 10/10 unit tests covering edge cases, tag combinations, guarantee tiers, and real dataset validation.
  - **Recruitment Matrix UI & Verification:**
    - `app/stores/recruit.ts`: Reactive Pinia store managing selected tags (up to 5), server pool (`global` vs `cn`), and combinations.
    - `app/pages/recruit.vue`: Responsive Ember Editorial UI with tag selector, server pool toggle, guarantee tier badges, and operator avatar chips with rarity bars.
    - `app/config/modules.ts`: Registered `recruit: 'ready'` (`RCR-03`).
    - `tests/e2e/recruit.spec.ts`: 3 Playwright e2e tests covering header, tag selection, combination rendering, tag reset, and 360px layout sanity.
    - `scripts/take-screenshots.ts`: Output exactly the 8 required screenshots on port 3001 (`01-operator-kaltsit-header-1440.png` through `08-recruit-mobile-360.png`).
  - **Full Suite Verification:**
    - `lint`, `stylelint`, `typecheck`, `format:check`, `i18n:check`, `data:validate`, `test` (437/437 passed across 67 suites), `test:e2e` (138/138 passed), and `build` (production bundle 35.1 MB) all 100% green.

- **Mobile Layout Sanity, Official Subclasses, Module Lore Collapse & Combat Badges (`fix/mobile-layout-talents-archetypes-modules`):**
  - **Official Subclasses / Archetypes (`scripts/data/build-operators.ts`, `app/components/operators/`):**
    - Integrated `subProfDict` from `SanityGoneAK/arknights-gamedata` with `supportiveranger` fallback (`"Supportive Ranger"`).
    - Mapped `subclass` to human-readable names across all 434 operator summaries and details (e.g. `primcaster` $\to$ `Primal Caster`, `wandermedic` $\to$ `Wandering Medic`, `centurion` $\to$ `Centurion`, `lord` $\to$ `Lord`, `physician` $\to$ `Medic`).
    - Displayed human-readable subclass in `AkOperatorHero`, `AkOperatorCard`, `AkOperatorInfoPanel`, and the `/operators` filter dropdown.
  - **Talent Rendering & Dummy Talent Filtering (`AkOperatorTalentsPanel.vue`, `AkOperatorSkillsPanel.vue`, `scripts/data/build-operators.ts`):**
    - Fixed prop name from `:raw-text` to `:text` on `<AkRichText>` in `AkOperatorTalentsPanel.vue` and `AkOperatorSkillsPanel.vue`.
    - Filtered out technical/dummy talent candidates (`isHideTalent: true` or empty name/description or `"-"`) in `build-operators.ts` and `AkOperatorTalentsPanel.vue` (Blaze Alter now has 0 dummy talent cards).
  - **Modules Lore Toggle, Inspect Hint & Combat Module Types (`AkOperatorModulesPanel.vue`, `AkOperatorHero.vue`, `shared/utils/planner/modules.ts`, `AkModuleType.vue`, `PlannerGoalsTab.vue`):**
    - Collapsed lore (`mod.description`) behind `Show Lore / Story` toggle button for advanced modules (`ADVANCED`), keeping stats and stage upgrades immediately visible. Initial badges keep lore open.
    - Repositioned `&__art-inspect-hint` in `AkOperatorHero.vue` to `top: 16px; right: 16px;` (desktop) and `top: 12px; right: 12px;` (mobile) to avoid colliding with the stage switcher.
    - Included all combat modules with stages 1–3 in `shared/utils/planner/modules.ts` (types `X`, `Y`, `D`/`Δ`, `A`, `B`, including `uniequip_004_kalts` and `uniequip_004_phenxi`), excluding only `INITIAL`.
    - Added support and styling for all module types (`X`, `Y`, `Δ`, `A`, `B`, `SP`/`α`) in `AkModuleType.vue` and `PlannerGoalsTab.vue`.
  - **Mobile Layout Sanity (360px) on 4 Pages:**
    - `depot.vue` / `DepotItemCard.vue` / `AkStepper.vue`: exactly 2 columns on $\le 480$px (`grid-template-columns: repeat(2, minmax(0, 1fr))`), `AkStepper` with `max-width: 100%`, `flex-shrink: 0` buttons, zero button overlapping.
    - `farming.vue`: increased mobile header top padding; responsive crafting switch (`width: 100%`, flex).
    - `gacha.vue` / `GachaCalculator.vue`: responsive single column cards at $\le 480$px without horizontal scroll.
    - `SyncAccountModal.vue` / `AkModal.vue`: responsive internal vertical scrolling (`max-height: calc(100dvh - 32px)`, padding reduction), responsive email group (`flex-direction: column` on mobile).
  - **Screenshots Suite (`scripts/take-screenshots.ts`):**
    - Output directory auto-cleaned on startup; generated all 10 target screenshots (`01-operator-blaze-alter-hero-1440.png` through `10-gacha-desktop-1440.png`) on port `3001`.
  - **Verification & Testing:**
    - `lint`, `stylelint`, `typecheck`, `format:check`, `i18n:check`, `data:validate`, `test` (425/425 passed across 66 suites), `test:e2e` (135/135 passed across desktop/mobile/throttled), and `build` (production bundle 35 MB) all 100% green.

- **UI Audit Fixes & Gacha Banners Module (`fix/ui-audit-and-gacha`):**
  - **LMD & Currency Asset Resolution (`shared/utils/resolveAsset.ts`, `app/components/ui/AkItemIcon.vue`):**
    - Added `ITEM_ICON_DEFAULT_MAP` mapping currency and permit item IDs (`4001: 'GOLD'`, `4002: 'DIAMOND'`, `4003: 'DIAMOND_SHD'`, `7001: 'TKT_RECRUIT'`, `7003: 'TKT_GACHA'`, `7004: 'TKT_GACHA_10'`).
    - Added fallback candidate to Aceship items CDN (`PRIMARY_EQUIP_CDN_BASE/items/`).
    - Fixed LMD (`4001`) asset resolution in Planner and Depot to render official currency icon rather than text fallback.
    - Unit tests in `tests/unit/shared/resolveAsset.test.ts` (18 tests passing) and `tests/unit/components/ui/AkItemIcon.test.ts` (8 tests passing).
  - **Module Details Rich-Text & Lore Dossier (`app/components/operators/AkOperatorModulesPanel.vue`):**
    - Eliminated empty blocks in advanced module stages (Stage 2/3): filtered out parts without textual descriptions (`getVisibleStageParts`), merged stage blackboard variables (`getStageBlackboard`) for tag interpolation (`{atk_scale_m:0%}`, `{value}`).
    - Fixed prop name from `:raw-text` to `:text` on `<AkRichText>`.
    - Added module lore dossier section (`mod.description` from `uniequip_table.json`) for initial badges (`INITIAL`) and combat modules (`ADVANCED`).
    - Unit tests in `tests/unit/components/operators/AkOperatorModulesPanel.test.ts` (4 tests passing).
  - **Gacha & Banners Module (`GCH-02: ready`) (`app/pages/gacha.vue`):**
    - Implemented `/gacha` in Ember Editorial style according to `docs/design/mockups/banners.html`.
    - Banner cards (`app/components/gacha/GachaBannerCard.vue`): banner type ribbon header, banner art with watermark, CN dates, estimated Global dates (+175 days offset), countdown badge `IN ~X DAYS`, and rate-up operators list (6★ and 5★ avatars with rarity borders and links).
    - Segmented date switcher (`CN dates` vs `Estimated Global`) and type filter buttons (`All`, `Standard`, `Limited`, `Joint Operation`).
    - Headhunting treasury & spark calculator (`app/components/gacha/GachaCalculator.vue`): Orundum, OP, Single Permits (`TKT_GACHA`), Ten-roll Permits (`TKT_GACHA_10`) steppers, "Fill from Depot" integration, spark progress bar (`0 / 300`), exact Markov chain pity rate-up probability curve, simulation stepper, and milestone cards.
    - Mobile layout sanity: vertical stacking on `<= 480px` to guarantee zero horizontal overflow across 360px viewport in both EN and RU.
    - Registered `gacha` module as `ready` in `app/config/modules.ts`.
    - Unit and page tests in `tests/unit/shared/gacha.test.ts` (13 tests), `tests/unit/components/gacha/GachaBannerCard.test.ts` (3 tests), `tests/unit/components/gacha/GachaCalculator.test.ts` (3 tests), `tests/unit/pages/gacha.test.ts` (4 tests).

- **EN Source Switch (`SanityGoneAK`), `CE-6`/`LS-6` Farming Integration & Full UI Screenshot Suite (`feat/farming-lmd-exp-and-en-source`):**
  - **EN Game Data Switch & `appellation` Validation (`scripts/data/sources.config.ts`, `scripts/data/i18n-layers.ts`, `scripts/data/build-operators.ts`):**
    - Replaced frozen `Kengxxiao/ArknightsGameData_YoStar` (`2025-11-13`) with `SanityGoneAK/arknights-gamedata` (`en/gamedata/excel/`, pinned commit `b5ff1ff3c389d18d8c0fcfa30735bd90f1d1ac74`).
    - Added strict `isValidLatinAppellation` ASCII/Latin filter (`[\u0400-\u04FF]` and CJK rejected) in `scripts/data/i18n-layers.ts` and `scripts/data/build-operators.ts`.
    - Cleaned Cyrillic fallback names (`Вий` $\to$ `Viy`, `Снегурочка` $\to$ `Snow Maiden`, `Ботани` $\to$ `Botany`, `Укусик`, `Веточки` $\to$ `Twig`) in `data/i18n/wiki/operators.json` and `data/i18n/global-availability.json`.
    - Rebuilt `data/**`: Global operators increased `376` $\to$ `417` (`0` missing official EN names, `0` Cyrillic in EN names); `data/i18n/report.json` `official` strings increased `26,515 (84.54%)` $\to$ `30,055 (95.82%)`, `zh` decreased `2,981 (9.50%)` $\to$ `811 (2.59%)`; `data/` directory size grew `+0.37%` (`27.04 MB` $\to$ `27.14 MB`, well under 25% limit).
  - **`CE-6` (LMD) & `LS-6` (EXP) in Farming Optimizer (`shared/utils/farming/optimize.ts`, `shared/utils/farming/schedule.ts`, `app/stores/farming.ts`, `app/pages/farming.vue`):**
    - Verified `CE-1..CE-6` (`wk_melee_1..6`, 10–36 AP, `1,700..10,000` LMD `4001`) and `LS-1..LS-6` (`wk_kc_1..6`, 10–36 AP, `1,600..10,000` EXP `2001`–`2004`) against raw `stage_table.json` and live `arknights.wiki.gg` (`2026-10-17`).
    - Added `GUARANTEED_SUPPLY_STAGES` and `EXP_CARD_EQUIV_TO_2001` (`2001`: 1, `2002`: 2, `2003`: 5, `2004`: 10) to `shared/utils/farming/optimize.ts`, fixed `wk_kc_*` / `wk_toxic_*` IDs in `shared/utils/farming/schedule.ts`, and prioritized LP basis stages during integer rounding.
    - Updated `app/stores/farming.ts` (`activeDeficit`) to include LMD (`4001`, plus `resolvedCraftLmdCost` when `farmingAllowCrafting` is enabled) and EXP (`2001`–`2004` minus depot EXP stock in EXP-equivalent).
    - Kal'tsit full plan (`E0 L1 -> E2 L90`, `S1–S3 M3`, Module X Stage 3, empty depot) now includes `CE-6` (`192` runs / `6,912` AP for `1,914,296` LMD) and `LS-6` (`112` runs / `4,032` AP for `1,111,400` EXP), bringing total Sanity from `17,265` $\to$ `28,209` AP (`1,144` runs) on CN and `18,783` $\to$ `29,727` AP (`1,377` runs) on US.
    - Added unit tests in `tests/unit/shared/farming/optimize.test.ts` and `tests/unit/stores/farming.test.ts`; updated `docs/farming.md` and `docs/farming-audit.md`.
  - **UI Screenshot Suite (`scripts/take-screenshots.ts`):**
    - Added `screenshots/` to `.gitignore` and `npm run screenshots` (`scripts/take-screenshots.ts`) generating all 20 required desktop (`1440×900`) and mobile (`360×800`) screenshots on port `3001`.

- **Alternative Game Data Source Probe & Farming Audit Follow-up (`chore/data-source-probe`):**
  - **Alternative Game Data Repositories Audit (`docs/data-source-probe.md`):**
    - Audited 3 candidate repositories (`ArknightsAssets/ArknightsGamedata`, `ArknightsAssets/ArknightsAssets2`, `SanityGoneAK/arknights-gamedata`) against the current control (`Kengxxiao/ArknightsGameData` + `Kengxxiao/ArknightsGameData_YoStar`) via live GitHub API and raw HTTP requests (`2026-10-17`).
    - Confirmed `SanityGoneAK/arknights-gamedata` (`main` commit `b5ff1ff3`, EN `character_table.json` commit `a85e3a9d` `2026-10-14T11:35:27Z`) covers **36 / 36 (100%)** missing Global operators with official YoStar EN names, skills, talents, and modules, and passes **11 / 11 (100%)** of our Zod schemas (`scripts/data/schemas/`) in memory without changes.
    - Confirmed `ArknightsAssets/ArknightsGamedata` covers 36/36 operators (`3aaa25b6` `2026-10-14`), but fails 6/11 Zod schemas due to `arkprts` FlatBuffer serialization (`{}` instead of `[]` for empty arrays and keyed objects for `itemCost`).
    - Confirmed `ArknightsAssets/ArknightsAssets2` is a binary asset repository (`cn`, `en`, `voice` branches, `.png` sprites/avatars) with no JSON excel tables.
  - **CN `appellation` Field Reliability Audit (`docs/data-source-probe.md`):**
    - Audited `appellation` in CN `character_table.json` across 14+ operators (`char_1015_aglna2`, `char_4226_veen`, `char_4208_wintim`, `char_4223_botany`, Ursus operators, alters) and scanned all 434 playable operators.
    - Found 11 Ursus operators where CN `appellation` stores Russian Cyrillic strings (`"Вий"`, `"Снегурочка"`, `"Ботани"`, `"Роса"`, `"Истина"`, `"Зима"`, `"Гум"`, `"Лето"`, `"Абсент"`, `"Веточки"`, `"Позёмка"`), making unvalidated `appellation` unsuitable as an English display name without ASCII validation and `arknights.wiki.gg` override for CN-only operators.
  - **SilverAsh & Kal'tsit Skill Cost Audit & US Stage Filtering Proof (`docs/farming-audit.md`):**
    - Appended full raw JSON fragments (`allSkillLvlup` and `levelUpCostCond`), live `arknights.wiki.gg` API query results (`2026-10-17`), and 28-row comparison table (`Уровень | Предмет | Сырой JSON | Наш расчёт calculateCost | Wiki.gg | Совпадает`) for `char_172_svrash` and `char_003_kalts`.
    - Proved `3303` (Skill Summary - 3) count on SilverAsh S3 M1 is `6` in our JSON, `6` in raw CN (`Kengxxiao` `bee3f83c`) and EN (`SanityGoneAK` `a85e3a9d`, `Kengxxiao_YoStar` `57010cb5`), vs `8` on `arknights.wiki.gg/wiki/SilverAsh`.
    - Documented 3-layer CN-exclusive stage exclusion for `server = 'global'` (`build-stages.ts`, `fetch-penguin.ts`, `optimize.ts`) with 3 concrete stage proofs (`main_17-09` `17-10`, `act16side_04_perm` `GA-4`, `act52side_02` `YW-2`).

- **Farming Audit, Dual Simplex LP with Crafting Substitution & Dual-Source Skill Audit (`fix/farming-audit`):**
  - **Skill Verification & Upstream CN/EN Audit (`docs/planner.md`):**
    - Completed full line-by-line verification table (`wiki.gg` / `prts.wiki` / our calculation / matches) for SilverAsh (ranks 2→7, S1–S3 M1–M3) and Kal'tsit (S1–S3 M1–M3) with live query URLs and dates (`2026-10-17`).
    - Extracted raw `levelUpCostCond` / `masteryCosts` JSON fragments from 4 sources: `data/operators/char_172_svrash.json`, cached CN (`.cache/raw/zh_CN/character_table.json`), fresh upstream CN (`Kengxxiao/ArknightsGameData` commit `bee3f83c5d60590b5e1cd42b8d09d00ce32ab10d` `2026-10-16`), and frozen EN (`Kengxxiao/ArknightsGameData_YoStar` commit `57010cb5b2afea112cae57daa756b58676ba6850` `2025-11-13`).
    - Refuted stale-snapshot hypothesis: both fresh CN (`2026-10-16`) and frozen EN have `count: 6` Skill Summary - 3 (`3303`) for SilverAsh S1–S3 M1, while `arknights.wiki.gg/wiki/SilverAsh` has an erratum (`summary=8`).
    - Documented PR #41 resolution (`f5935c5c`) and PR #42 follow-up (`b260df5`).
  - **Farming Diagnostic & Root-Cause Audit (`docs/farming-audit.md`):**
    - Audited `S2-5`, `MN-4`, `GA-4`, `GT-4`, `CA-2`, `9-19`, `1-7`, `14-8`, `17-10` against live Penguin Stats API (`2026-10-17`) and `data/penguin/cn.json`.
    - Confirmed `1-7` (`main_01-07`) was present in `cn.json` and `stages.json`, and explained why `S2-5` was chosen over `1-7`: `resolveDemand` unrolled 397× `30012` (Orirock Cube) into 1,191× `30011` (Orirock), while `optimizeFarming` v1 matched only exact `itemId === '30011'` without crafting substitution.
    - Fixed server attribution bug in `scripts/data/build-stages.ts` (286 CN-only stages were marked `global`) and stored `exist`, `openTime`, `closeTime` in `data/penguin/{cn,us,benchmark}.json`.
  - **Dual Simplex LP + Crafting Substitution (`shared/utils/farming/optimize.ts`, `docs/farming.md`):**
    - Replaced v1 single-item greedy selector with a Dual Simplex Linear Programming solver (`solveContinuousLpDualSimplex`) + Workshop recipe equivalence (`Cube = 3 Orirock`, `Cluster = 15 Orirock`, `Skill Summary 2 = 3 × Summary 1`, `Summary 3 = 9 × Summary 1`, T3 = 12 × T1) and `allowCrafting` toggle (default `true`).
    - Excluded closed temporary events (`openTime > now` or `closeTime <= now`) and non-existent stages (`exist === false`).
    - Reduced Kal'tsit full deficit farming cost from **33,969 AP (2,240 runs)** to **17,373 AP (841 runs)** on CN, and from **116,222 AP (7,798 runs)** to **18,864 AP (1,068 runs)** on US, recommending `1-7` and `CA-5`.
  - **Farming UI & Unit Tests (`app/pages/farming.vue`, `tests/unit/shared/farming/optimize.test.ts`):**
    - Added `allowCrafting` segmented toggle, per-item drop rate (`%/run`) and expected yield on stage cards, and item icons in the uncovered items block.
    - Added unit tests for closed stage filtering, recipe substitution (`1-7` vs `S2-5`, `CA-5` vs `CA-2`), and Kal'tsit comparative sanity & monotonicity on CN and US.

- **Audit Followup, Kal'tsit LMD Recalculation, AkModuleType & Dual-Source Audit (`fix/audit-followup`):**
  - **Merge Policy (§14 & PR Template) Update:**
    - Updated `AGENTS.md` §14 and `.github/pull_request_template.md`: agent autonomously merges its PRs (including `.github/**`, CI/CD, dependencies, licenses, disclaimers, and auth code). Stops only for: secrets/tokens/.env.example, prod Supabase migrations/RLS, Yostar login integration, weakened tests, and >25% dataset/bundle growth.
  - **Kal'tsit Combat Modules & LMD Cost Resolution:**
    - Resolved LMD discrepancy: verified against official game data and PRTS Wiki that each 6★ combat module costs 80,000 (St1) + 100,000 (St2) + 120,000 (St3) = 300,000 LMD and 12 Module Data Blocks.
    - Base E0 L1 -> E2 L90 cost is strictly 1,334,796 LMD (1,124,796 Level LMD + 210,000 Evolve LMD; skills cost 0 LMD).
    - Было / Стало:
      - Targets 0 modules: было 1,534,796 LMD -> стало 1,334,796 LMD (+0 LMD from modules).
      - 1 combat module (X) to St 3: было 1,734,796 LMD -> стало 1,634,796 LMD (+300,000 LMD).
      - All combat modules (X + Y) to St 3: 1,934,796 LMD (+600,000 LMD).
    - Added unit test assertions in `tests/unit/stores/planner.test.ts`. Documented full Kal'tsit and Fiammetta module cost tables in `docs/planner.md`.
  - **Dual-Source Skill Verification & Raw Snippet:**
    - Live queries to `arknights.wiki.gg` (MediaWiki API) and `prts.wiki` on 2026-10-16.
    - Documented element-by-element verification for SilverAsh (ranks 2->7, S1-S3 M1-M3) and Kal'tsit (S1-S3 M1-M3) in `docs/planner.md`.
    - Documented raw `levelUpCostCond` snippet for SilverAsh S3 M1 (`skills[2].masteryCosts[0]`).
    - Explained why SilverAsh S3 M1 costs 6 Skill Summary - 3 (`3303`) while Kal'tsit costs 8: launch 6★ operators (2019) have 6-book cost, whereas post-launch operators have 8-book cost. Added unit test in `tests/unit/shared/planner/planner.test.ts`.
  - **`AkModuleType` Badge Component:**
    - Scanned all 434 operators: confirmed unique `typeName2` values are `['A', 'B', 'D', 'X', 'Y']`.
    - Created `app/components/ui/AkModuleType.vue` (Ember Editorial flat badge style, normalizes `D` to `Δ` with Delta screen-reader label, handles `X`, `Y`, `A`, `B`, does not render when empty/undefined).
    - Integrated into `PlannerGoalsTab.vue`, `PlannerRoadmapTab.vue`, `AkOperatorModulesPanel.vue`, and showcased in `app/pages/_ui.vue`.
    - Unit tests in `tests/unit/components/ui/AkModuleType.test.ts` (5 tests passing).
  - **Farming Details & Server Reset:**
    - Clarified the 26 vs 30 unmatched stages: exactly 30 pseudo-stages in `data/stages.json` have `matchedGameData: false` (26 CC/event supply boxes & recruitment, plus 4 event lottery gachaboxes).
    - Analyzed Kal'tsit material deficit on CN vs US at threshold 300: all farmable items exist on both servers, but US has ~3.5× fewer candidate stages due to sample size. Proposed lowering US threshold to 100-150 in future update.
    - Added live wiki confirmation URLs for 04:00 daily reset to `docs/data-sources.md`.
  - **Audit Screenshots:** Captured all requested 1440 and 360 viewports into artifacts directory.
  - **Crafting Included LMD Accounting:**
    - Implemented `totalLmdNeeded` and `missingLmd` in `app/stores/planner.ts`. In crafting included mode, workshop craft fees (`resolvedCraftLmdCost`) are included in both the LMD row (`Need`/`Missing`) and sidebar `Total needed`, while direct deficit mode reflects raw promotion/skill LMD.
    - Added unit test in `tests/unit/stores/planner.test.ts` covering switching between direct deficit and crafting included modes.
  - **Unbounded Font Numerals & AkOperatorName Cleanup:**
    - Configured `@font-face` for `Unbounded` in `app/assets/styles/_fonts.scss` with `unicode-range: U+0020-002C, U+002E-002F, U+003A-00B6, U+00B8-00D6, U+00D8-FFFF`, strictly restricting Unbounded to letters and symbols.
    - Numerals `0-9`, hyphen `-`, middle dot `·`, and multiplication `×` fall back cleanly to `Golos Text` / system font stack.
    - Downloaded local offline font TTFs to `public/fonts/` for offline PWA compliance. Removed temporary `AkOperatorName.vue` component and updated all call sites to direct text bindings.
  - **Dual-Source Live Skill Verification (`docs/planner.md`):**
    - Performed live HTTP queries to `arknights.wiki.gg` (MediaWiki API) and `prts.wiki` (2026-10-15) for SilverAsh (1->7, S1-S3 M1-M3) and Kal'tsit (S1-S3 M1-M3).
    - Resolved the D32 Steel discrepancy: SilverAsh S3 M1 costs 6× Skill Summary - 3, 3× Optimized Device, 4× Oriron Cluster, and does NOT use D32 Steel. D32 Steel is used on E2 (4), S1 M3 (6), and S2 M3 (6). The "8" on wiki referred to Skill Summary - 3 on later 6★s (like Kal'tsit) vs 6 on release 6★s.
  - **Depot v0 Migration & DEVIATIONS.md / Known Issues:**
    - Updated `docs/design/DEVIATIONS.md` with comparative tables for `/depot` and `/farming`. Resolved depot v0 migration item in `docs/known-issues.md`.
  - **Farming Metrics, Optimizer Math & Data Sources Documentation:**
    - Audited Penguin Stats drop matrix: CN discarded 706 / 8,091 (8.73%); US discarded 2,948 / 5,079 (58.04%) by threshold < 300. Listed first 26 unmatched pseudo-stages (all random boxes/recruit).
    - Documented greedy with byproduct deduction mathematical model in `docs/farming.md` and explained why LP simplex solver is unsuitable for integer stage clustering.
    - Documented Penguin Stats CC BY-NC 4.0 license quote and polite crawler policy in `docs/data-sources.md`. Documented server reset timezones (CN UTC+8 04:00, US UTC-7 04:00).
    - Documented data staleness warning (>30 days) and sanity estimate disclaimer (* Estimate).
  - **Screenshots:** Captured 8 required screenshots (`planner-goals-1440x900.png`, `planner-goals-360x800.png`, `planner-materials-1440x900.png`, `planner-materials-360x800.png`, `depot-filtered-1440x900.png`, `depot-filtered-360x800.png`, `farming-plan-1440x900.png`, `farming-plan-360x800.png`).

- **Farming Efficiency Module (`FRM-07: ready`) (`feat/farming`):**
  - **Data Pipelines & Integration:**
    - Created `scripts/data/fetch-penguin.ts` (`npm run data:penguin`): fetches, filters (sample size >= 300, positive apCost), and normalizes Penguin Stats drop matrix into `data/penguin/cn.json` and `data/penguin/us.json`, with fallback `data/penguin/benchmark.json`.
    - Fixed stage ID normalization in `scripts/data/build-stages.ts` for stages ending in `_rep` and `_perm` to resolve against base stage code/name. Mapped 1,590 stages (+523) and marked resolved in `docs/known-issues.md`.
    - Created `.github/workflows/update-penguin.yml` for weekly scheduled & manual dispatch updates via PR, documented in `docs/data-update.md`.
    - Documented Penguin Stats CC BY-NC 4.0 license attribution and server reset timezones in `docs/data-sources.md`.
  - **Optimization Core & Schedule Engine (`shared/utils/farming/`):**
    - Pure calculation engine `optimizeFarming` (`shared/utils/farming/optimize.ts`): models stage recommendations with byproduct deductions, expected sanity costs, natural sanity regen days, and OP equivalents with monotonicity guarantee.
    - Weekly supply stage schedule engine `schedule.ts`: extracts open stages based on `zone_table.json` weekly schedules, server local time with 04:00 daily reset (CN UTC+8, Global UTC-7), and boundary tests.
    - Documented mathematical formulation and assumptions in `docs/farming.md`.
  - **State Management & UI:**
    - Created `app/stores/farming.ts` managing offline local snapshots, active server matrix, and schedule selection.
    - Added user settings in `app/stores/settings.ts` and `app/pages/settings.vue` for max sanity (default 135) and regen rate (default 6 min).
    - Built Ember Editorial farming view `app/pages/farming.vue` matching `docs/design/mockups/farming.html`: best stages list, run counts, total cost summary cards, interactive supply schedule, empty/loading/error states, and CC BY-NC 4.0 footer attribution.
    - Added direct navigation button from `app/components/planner/PlannerMaterialsTab.vue` to `/farming`.
    - Marked `farming` status as `'ready'` in `app/config/modules.ts`.
  - **Design & Quality Assurance:**
    - Documented mockup comparison in `docs/design/DEVIATIONS.md`.
    - Unit tests: `schedule.test.ts` (11 tests), `optimize.test.ts` (7 tests), `stores/farming.test.ts` (4 tests), `pages/farming.test.ts` (3 tests).
    - Playwright e2e tests: `tests/e2e/farming.spec.ts` (navigation, calculation, schedule interactions) and `layout-sanity.spec.ts` (verified all 10 viewports and locales without overflow or raw i18n keys).
    - Captured artifacts: `farming-1440x900.png`, `farming-360x800.png`, `farming-empty-1440x900.png`.

- **Planner Audit & Precision Polish (`fix/planner-audit`):**
  - **6★ Module Unlock Cost & Skills Live Verification (`docs/planner.md`):**
    - Verified Stage 0→1 6★ module unlock cost against official data and live Terra Wiki (`https://arknights.wiki.gg/wiki/Fiammetta`, `Operator_Module` on 2026-10-15): 4× Module Data Block, 2× T5 Material, 80,000 LMD. 100% matched.
    - Verified Ranks 1→7 and Truesilver Slash M1→M3 against live `https://arknights.wiki.gg/wiki/SilverAsh` (2026-10-15). Noted wiki erratum: Truesilver Slash M1 on wiki.gg lists 8 Skill Summary - 3, but official CN/EN game data is 6.
  - **Initial Module Exclusion & Multi-Module Goal Management:**
    - Excluded non-combat initial/mission badges (`*_001_*` / `type === 'INITIAL'`) via `isPlannerModule` / `getPlannerModules` in `shared/utils/planner/modules.ts`.
    - Initial target module stages default to 0. "Max Target" maximizes ONLY user-selected modules (or picks the first main combat module if none selected).
    - Verified against 4-module operator (Fiammetta `char_300_phenxi`: 1 initial badge, 2 combat modules X/Y, 1 special module ISW-α).
  - **Operator Selection Localization & Filter Correction:**
    - Corrected specialist filter key in `OperatorSelectModal.vue` from `SPECIAL` to `SPECIALIST`.
    - Localized operator class names in filter tabs and operator cards via `t('operators.classes.' + op.class)`.
  - **Materials Breakdown: Craft & Farm Separation:**
    - Under "Crafting included" mode, separated materials into dedicated **Workshop Crafting** block (recipes, run count, target item yield, ingredients, and LMD cost) and **Farming Deficit** block (raw materials required from stages).
    - Main table shows direct deficit (`Missing = Math.max(0, need - have)`) for that specific item along with a "Craftable" badge (`AkBadge`).
    - Top header "Missing items" counter tracks only raw items that require farming.
  - **Roadmap Interactivity: Depot Stock Deduction & Undo:**
    - "Mark as Done" prompts user with a confirmation modal (`AkModal`): "Deduct materials from depot?" (default: checked).
    - Added "Undo" button and history tracking (`undoRoadmapStep`), cleanly refunding deducted materials and LMD back to depot and restoring previous state.
  - **UI & Typography Polish:**
    - Removed duplicate "Planner" title above sidebar list in `PlannerSidebar.vue`.
    - Updated "Return to Command" to "Home" (`common.backToDashboard`) in `en.json` and `ru.json`.
    - Harmonized page header action buttons to unified `AkButton variant="secondary" size="sm"`.
    - Implemented `formatWordDigits` utility (`app/utils/typography.ts`) and `.u-font-alt-num` styling to render numbers inside words (e.g. `Mon3tr`) in `Golos Text` font, avoiding distorted numerals in `Unbounded`.
  - **Documentation & Tests:**
    - Updated `docs/design/DEVIATIONS.md` with `/depot` and `/planner` mockup vs. implementation tables and depot v0 migration explanation.
    - Added unit tests: `modules.test.ts`, `typography.test.ts`, `OperatorSelectModal.test.ts`, `PlannerMaterialsTab.test.ts`, and updated `planner.test.ts` & `PlannerRoadmapTab.test.ts`.

  - Completed preparatory commit `fix: audit planner and data inspection` (`60cbba3`):
    - Added operator data inspection script `npm run data:inspect -- <operatorId>` (`scripts/data/inspect-operator.ts`).
    - Verified translations and keys for SilverAsh (`char_172_svrash`), Fiammetta (`char_300_phenxi`), and Makoto Yuki (`char_4217_makoto`). Documented discrepancies with past reports (canonical ID `char_4217_makoto`, official Latin skill names `'Provocate'`, `'Paenitete'`, `'Reponite'`, talents `Sufferer of Tribulations`, `Herald of Revelations`).
    - Verified promotion, leveling and mastery costs against live `arknights.wiki.gg` (2026-10-14 queries): SilverAsh E1->E2 (180,000 LMD, 4 Dualchips, 4 D32 Steel, 6 White Horse Kohl), E2 Lv1->Lv90 (750,000 EXP, 744,955 LMD), Truesilver Slash M1 (6 Skill Summary - 3, 3 Optimized Device, 4 Manganese Trihydrate). All 100% matched `calculateCost`.
    - Updated comparative design table for `/depot` and `/planner` in `docs/design/DEVIATIONS.md` and documented depot v0 migration rationale (compatibility with flat external JSON dumps).
    - Captured audit screenshots (`depot-1440x900.png`, `depot-360x800.png`, `planner-1440x900.png`, `planner-360x800.png`).
  - Implemented Roadmap core calculation in `shared/utils/planner/roadmap.ts` (`calculateRoadmap`) and updated types in `types.ts`:
    - Strict chronological step order: level up to current elite phase maximum, promotion, level up to target, common skill ranks (1..7), skill masteries (M1..M3), and module stages (1..3).
    - Added cumulative cost tracking (`cumulativeCosts`) aggregating LMD, EXP, and material requirements monotonically at every step.
    - Added next step detection (`isNextStep` on immediate step, `nextStepId` on root roadmap object).
    - Computes readiness based on warehouse stock (`isReady`, `missingItems`, `missingLmd`, `missingExp`, `completionPercent`).
  - Implemented Plan JSON Import/Export & Share Code Engine:
    - Versioned schemas (`app/schemas/planner.ts`): Zod validation, change preview calculation (`computePlannerImportPreview`), and merge/replace import modes.
    - Compact share code engine (`shared/utils/planner/shareCode.ts`): JSON serialization, `CompressionStream('deflate-raw')` compression, base64url encoding, IEEE 802.3 CRC-32 checksum verification, and `MAX_SHARE_CODE_LENGTH = 8192` safety guards.
    - URL query sharing: navigating to `/planner?plan=<shareCode>` displays the import confirmation dialog with live plan change preview without auto-applying.
  - Interactive UI Components:
    - `PlannerRoadmapTab.vue`: milestone cards with "Next Step" accent badge, cumulative cost summary, shortage indicators, readiness filtering, and "Mark as Done" action.
    - `PlannerJsonModal.vue`: 3-tab modal for JSON Export (copy/download), Share Code (copy code/share link), and Import (paste JSON or share code, change preview, merge vs. replace selection).
  - Deferred Canvas infographic recorded in `docs/known-issues.md`.
  - Test suites:
    - `tests/unit/shared/planner/roadmap.test.ts`: step ordering, next step marking, cumulative costs monotonicity.
    - `tests/unit/shared/planner/shareCode.test.ts`: round-trip encoding/decoding, checksum mismatch detection on tampered payloads, unsupported version rejection, max length enforcement.
    - `tests/unit/components/planner/PlannerJsonModal.test.ts`: modal tabs rendering, export display, share code generation, import preview.
    - `tests/unit/components/planner/PlannerRoadmapTab.test.ts`: component rendering, filtering and step apply events.
    - `tests/unit/stores/planner.test.ts`: import/export JSON (merge/replace), exportShareCode/importShareCode, roadmap step application.
    - `tests/e2e/planner.spec.ts`: full planner workflow, share code URL import query flow, and multi-breakpoint layout sanity.

- **Operator Planner Module (`PLN-01: ready`) & Depot Polish (`feat/planner-ui`):**
  - Completed preparatory commit `fix: depot polish and test stability` (`a71afdd`):
    - Stabilized network & CPU throttled Playwright tests in `tests/e2e/throttling.spec.ts` (dedicated `throttled` project, `workers: 1`, `timeout: 180s`, verified 5 consecutive passes).
    - Refined depot filtering to hide non-progression items by default via `isPlanItem` (`shared/constants/planItems.ts`).
    - Documented workshop formula for synthesis LMD costs and EXP card conversion in `docs/workshop.md`.
  - Implemented typed Zod schemas and versioning in `app/schemas/planner.ts` (`CURRENT_PLANNER_SCHEMA_VERSION = 1`, `PlanItemSchema`, `PlannerDataSchema`, automated v0 migration, automated corrupted payload backups `arkcalc_planner_corrupted_<timestamp>`).
  - Created Pinia store `usePlannerStore` (`app/stores/planner.ts`):
    - Multi-plan management backed by `StorageAdapter` (`IndexedDbAdapter` / `MemoryStorageAdapter`).
    - Operator details cache (`operatorDetailsCache`) and hash-based plan cost memoization (`costMemoCache`).
    - Aggregated demand calculation (`aggregatedDemand`) using calculation core `calculateCost` (`shared/utils/planner`).
    - Automated EXP card distribution using `planExpCards`.
    - Integrated warehouse inventory and multi-tier crafting deficit calculation via `resolveDemand` (`shared/utils/workshop`).
    - Recalculation benchmark: 35+ plans recalculate in <90ms (well under the 100ms threshold).
  - Built planner UI components:
    - `OperatorSelectModal.vue`: search and class filter modal for adding operators to plans.
    - `PlannerSidebar.vue`: plan cards with `AkAvatar`, progress indicators, delete buttons, and TOTAL NEEDED summary (LMD, EXP cards, Missing items).
    - `PlannerGoalsTab.vue`: hero card, steppers and sliders for Level, Elite (0..2), Skills (1..7), Masteries (M1..M3), Modules (Stage 1..3), and "Max Target" / "Next Goal" quick actions.
    - `PlannerMaterialsTab.vue`: NEED / HAVE / MISSING breakdown table, crafting toggle ("Crafting included" vs "Direct deficit"), and navigation to farming.
    - `PlannerRoadmapTab.vue`: roadmap placeholder tab matching design specifications.
  - Page integration:
    - `app/pages/planner.vue`: full-featured planner page with loading, empty, ready, and corrupted storage states, zero horizontal scroll from 360px to 1920px.
    - `app/pages/depot.vue`: connected active plan filters ("Only needed in plans", "Only missing"), added dev-only "Fill from plans" helper (`import.meta.dev`).
    - `app/pages/index.vue`: connected "Your plans" dashboard widget to `usePlannerStore` showing active training goals.
  - Updated module registry in `app/config/modules.ts` (`PLN-01: ready`).
  - Added comprehensive test suites:
    - `tests/unit/stores/planner.test.ts`: 10 unit tests covering CRUD, deficit calculation, crafting toggle, 35+ plans benchmark, and corrupted data recovery.
    - `tests/e2e/planner.spec.ts`: full workflow e2e test (add 2 operators, materials recalculation, depot integration, reload persistence) and multi-breakpoint layout sanity.
  - All CI verification suites 100% green: `lint`, `stylelint`, `typecheck`, `format:check`, `i18n:check`, `data:validate`, `test` (319 passed), `test:e2e` (132 passed), and `build`.

  - Completed workshop engine audit in preparatory commit `fix: workshop engine audit`:
    - Resolved e2e test count accounting (investigated 126 vs 125, confirmed 126 full tests across 9 files, logged Slow 4G throttling timeout observation in `docs/known-issues.md`).
    - Upgraded `resolveDemand` recipe traversal to strict DAG topological order using Kahn's algorithm (`getTopologicalOrder`); added unit tests verifying same-tier recipe ordering (`Light Building Material` 3131 and `Carbon Stick` 3112, both T2) and consumer-before-ingredient DAG invariant.
    - Updated `docs/workshop.md` with explicit `data/recipes.json` ID references (`mf_5`..`mf_12`, `wf_39`..`wf_54`) and full field citations.
    - Verified Orirock Concentration (`30014`) and White Horse Kohl (`30074`) synthesis formulas against live `arknights.wiki.gg` (2026-10-14 queries) and documented full comparison table.
    - Documented Nuxt 4 `.nuxt/build.lock` concurrency mechanics and isolation via `NUXT_BUILD_DIR` and `NUXT_IGNORE_LOCK=1`.
  - Built pure `StorageAdapter` abstraction layer in `app/utils/storage/` (`IndexedDbAdapter` using zero external dependencies, native Promise-based `window.indexedDB`, and automatic SSR fallback to `MemoryStorageAdapter`).
  - Created versioned depot schema with migrations and validation in `app/schemas/depot.ts` (`CURRENT_DEPOT_SCHEMA_VERSION = 1`, automated legacy v0 flat map migration, corruption detection with automated preservation backup `arkcalc_depot_corrupted_<timestamp>`).
  - Implemented Pinia store `useDepotStore` in `app/stores/depot.ts` with asynchronous initialization, reactive currencies (`lmd`, `orundum`, `originitePrime`), item stock manipulation, and JSON export/import.
  - Implemented UI components:
    - `DepotItemCard.vue`: responsive card with `AkItemIcon`, localized item name via `resolveI18nString` (ru -> en -> zh), `AkTranslationBadge` for machine/community/stale strings, and `AkStepper`.
    - `DepotJsonModal.vue`: modal with Export (copy to clipboard, download `.json`) and Import (file upload, syntax validation, change diff preview showing currency and item quantity deltas, and confirmation).
  - Built `/depot` page in `app/pages/depot.vue` matching `docs/design/mockups/depot.html`:
    - Left aside with search input, disabled plan toggles with "Soon" badge and explanatory tooltip, item type filter (`All`, `Materials`, `Chips`, `EXP`), and JSON modal trigger.
    - Top currency bar displaying LMD (`4001`), Orundum (`4003`), and Originite Prime (`4002`) with quantity steppers.
    - Grouped inventory grid partitioned by tiers (Tier 5 down to Tier 1) and sorted by canonical game `sortId`.
    - Loading, empty, and storage error states.
    - 100% layout sanity across all viewports from 360px up to 1920px without horizontal overflow.
  - Synchronized localization keys in `i18n/locales/en.json` and `ru.json` (`npm run i18n:check` passing).
  - Updated module status in `app/config/modules.ts` to `'ready'` (`INV-05: ready`).
  - Added unit test suite `tests/unit/schemas/depot.test.ts`, `tests/unit/stores/depot.test.ts`, `tests/unit/components/depot/DepotItemCard.test.ts` (all passing).
  - Added E2E Playwright test suite `tests/e2e/depot.spec.ts` (4 tests: header/currency bar, item increment and persistence across page reload in IndexedDB, filters/search, JSON export/import with diff preview). Total E2E tests grew to 130 (100% passing).
  - All CI verification suites green: lint, stylelint, typecheck, format:check, i18n:check, data:validate, test (295 unit tests), test:e2e (130 tests), and build.

- **Workshop Crafting Engine Core (`feat/workshop-engine`):**
  - Implemented pure TypeScript calculation core in `shared/utils/workshop/` (`recipeGraph.ts`, `resolveDemand.ts`, `types.ts`, `index.ts`) with zero Vue/Pinia/network dependencies.
  - Built `RecipeGraph` indexing formulas from `data/recipes.json` and item tiers from `data/items.json`. Defaulted allowed kinds strictly to `'synthesis'` and `'manufacture'`; chip conversions disabled by default and enabled via `allowConversions: true`.
  - Implemented cycle detection in `RecipeGraph` using DFS traversal, `visited` path tracking, and `maxDepth` limit (default 15). Verified cycle detection across all 8 reciprocal chip pairs.
  - Implemented hierarchical top-down demand resolution (`resolveDemand`) traversing from tier 5 down to tier 1. Satisfies requirements from warehouse stock first, computes craft batches (`times = ceil(deficit / resultCount)`), returns surplus output to `leftoverStock`, sums crafting LMD costs (`lmdForCrafting`), and propagates raw ingredients to `rawDeficit`.
  - Accounted explicitly for Dualchips (Factory manufacture), Chip Catalysts (`32001`, uncraftable shop items entering `rawDeficit`), and class Chip / Chip Pack reciprocal conversions (executed up to available donor stock at 3:2 ratio).
  - Calculated expected mathematical value ($\mathbb{E}[\text{count}]$) of Workshop byproducts when `byproducts: true` is enabled, rounded to 6 decimal places.
  - Verified core mathematical monotonicity invariant: $\text{rawDeficit}_{\text{no-stock}} \ge \text{rawDeficit}_{\text{with-stock}}$ across multi-tier material trees.
  - Documented complete architecture, formulas, conversion pairs, and edge cases in `docs/workshop.md`.
  - Added 3 deferred tracking entries to `docs/known-issues.md`: Penguin stage suffix matching (`_rep`, `_perm`), chunked translation of descriptions, and code licensing owner decision.
  - Added comprehensive test suite in `tests/unit/shared/workshop/workshop.test.ts` (33 tests covering T2->T3 chains, mixed stock, surplus leftovers, all 8 cycle pairs, monotonicity invariant, determinism, byproducts, and array/map inputs).
  - All verification suites passing cleanly: 290 unit tests (42 files), 126 E2E tests, typecheck, lint, stylelint, format, i18n, and production build.

  - Removed unconfirmed manual overrides from `data/i18n/overrides/`, strictly enforcing valid URL sources in `ManualOverrideEntrySchema`. Moved Fiammetta Module A (`uniequip_004_phenxi.name`) to `data/i18n/machine/modules.json`.
  - Clarified licensing scope in `README.md`: `data/i18n/wiki/*.json` files are licensed under CC-BY-SA 4.0; all application code, cores, and scripts are licensed under MIT.
  - Built automated pipeline in `scripts/data/translate-missing.ts` with `--analyze`, `--export`, and `--import` modes. Implemented template deduplication collapsing 2,139 raw string instances to 493 unique templates (139k chars, ~209k tokens).
  - Translated and validated Priority 1 & 2 categories (100% of operator names, 19 skill names, 15 talent names, 83 module names, plus high-priority skill descriptions), bringing machine-translated keys to 336 (1.07%) and decreasing remaining ZH strings to 2,981.
  - Cross-matched 1,620 Penguin Stats farming stages (US & CN) against game client `stage_table.json`: 1,067 matched with official localized titles; 553 pseudo-stages (gachaboxes, supply crates, reruns) flagged with `matchedGameData: false` in `data/stages.json`.
  - Documented patch-by-patch data update workflow in `docs/data-update.md`.
  - All tests passing: 257 unit tests, 126 E2E tests, typecheck, lint, stylelint, format, i18n, and production build clean.

- **I18n Wiki Licensing, Community Source Semantics & Glossary Isolation (`fix/i18n-wiki-audit`):**
  - Conducted legal and licensing audit of `arknights.wiki.gg`: verified CC-BY-SA 4.0 license (checked 2026-10-13 on `https://arknights.wiki.gg/wiki/Arknights_Terra_Wiki:Copyrights`), confirmed API harvesting allowed under `robots.txt` and Terms of Service with identified `User-Agent`.
  - Added CC-BY-SA 4.0 attribution blocks to `README.md`, `docs/data-sources.md`, default layout footer (`app/layouts/default.vue`), and localized string dictionaries (`i18n/locales/{en,ru}.json`).
  - Added `'community'` provenance to `I18nSourceSchema`: distinguished official Global EN strings scraped from wiki.gg (`source: 'wiki'`) from unofficial fan-translated CN-only content (`source: 'community'`) based on `global-availability.json` (22 CN-only operators identified via `Category:CN_Operator`).
  - Made `I18nStringSchema.source` strictly required (no defaults/optionals), enforcing explicit provenance throughout all data generation pipelines (`build-operators.ts`, `build-items.ts`, `build-constants.ts`).
  - Implemented strict `ManualOverrideEntrySchema` and validation rules for `data/i18n/overrides/` ensuring mandatory `text`, `author`, `note`, and valid verifiable `source` URL or owner confirmation (tested in `tests/unit/data/overrides-rules.test.ts`).
  - Segmented terminology glossary (`scripts/data/glossary.ts`) into isolated functional categories: `operators`, `classes`, `subclasses`, `factions`, `items`, `skills`, `talents`, and `terms`.
  - Audited glossary collisions: identified single intra-category conflict `点燃` under `skills` (`Ignition` vs `Ignite`, saved in `data/i18n/glossary-conflicts.json`), and isolated cross-category polysemy `鞭刃` (`Whislash` in `operators` vs `Whip Sword` in `skills`, saved in `data/i18n/glossary-cross-category.json`).
  - Reached 100% wiki coverage across all 60 operators missing from frozen EN repository (including aliases `Kal'tsit Esperanta` and `Viy`), storing structured translation cache in `data/i18n/wiki/operators.json`.
  - Added visual `'COMM'` badge variant to `AkTranslationBadge.vue` (`ak-translation-badge--community`, cyan accent `#00e5ff`) with localized explanatory tooltip and showcase entry in `app/pages/_ui.vue`.
  - Provenance distribution: Official 26,515 (84.54%), Wiki 901 (2.87%), Community 632 (2.01%), Manual 1 (0.00%), Machine 0 (0.00%), ZH only 3,316 (10.57%), Stale 330.
  - Verified 100% test pass rate across unit tests (253 tests), Playwright E2E tests (126 tests), lint, stylelint, typecheck, format, i18n, and production build.

- **Multi-layered I18n String Source System & Provenance (`feat/i18n-layers`):**
  - Designed and implemented 5-tier string provenance priority in `scripts/data/i18n-layers.ts`: `manual` (overrides in `data/i18n/overrides/`) > `official` (official EN game repo) > `wiki` (parsed community wiki translations from `arknights.wiki.gg`) > `machine` > `zh` (Chinese source text).
  - Built bidirectional game terminology glossary builder in `scripts/data/glossary.ts` generating `data/i18n/glossary.json` (3,377 unique Chinese terms mapped across 392 operators, 8 classes, 70 subclasses, 1,104 items, 1,127 skills, 564 talents, and 118 UI terms) and `data/i18n/glossary-conflicts.json` resolving conflicts by occurrence frequency.
  - Added wiki translations scraper `scripts/data/fetch-wiki-translations.ts` fetching official names, skills, talents, and modules for 58 operators missing from frozen EN repository (`data/i18n/wiki-translations.json`).
  - Added formatting & placeholder parity validator `scripts/data/validate-translation.ts` checking tag consistency (`<@ba...>`, `</>`), format placeholders (`{atk:0%}`), newlines, and numbers.
  - Implemented stale detection (`checkSkillLevelStale`, `checkTalentCandidateStale`, `checkModuleStale`): flags `stale: true` for 330 string instances where CN mechanics, blackboard parameters, or tag sets updated after the EN repository freeze date (2025-11-13).
  - Fixed Fiammetta (`char_300_phenxi`) Module A (`uniequip_004_phenxi`): previously displayed Chinese `菲亚梅塔特限证章`, now resolved to `"Fiammetta's Specialized Badge"` (`source: 'manual'`).
  - Generated full provenance report `data/i18n/report.json`: 26,515 official (84.54%), 1,456 wiki (4.64%), 1 manual (0.00%), 2 machine (0.01%), 3,391 ZH fallback (10.81%), 330 stale instances.
  - Created accessible `AkTranslationBadge.vue` component with tooltip advisories for machine (`MT`) and outdated (`STALE`) translations, showcased in `app/pages/_ui.vue` and integrated across operator detail panels and operator cards.
  - 100% test pass rate (248 unit tests, 126 Playwright E2E tests), typecheck, lint, stylelint, format, i18n, data integrity, and production build clean.

- **Operator Art & Detail Hero Redesign (`fix/operator-art`):**
  - Completed upstream resource repository exploration (`yuanyan3060/ArknightsGameResource`) for `avatar` (180x180 px, avg 52.9 KB), `portrait` (180x360 px, avg 106-113 KB), and `skin` (full arts, avg 2.07 MB, up to 4.2 MB; skins avg 2.43 MB, up to 5.7 MB) with live Range GET measurements across 30 operators, documented in `docs/assets.md`.
  - Added new `'art'` asset type in `shared/utils/resolveAsset.ts` with multi-tier fallback (`thumbnail` -> E2 art `_2b.png` / E1 `_1b.png` -> fallback E1 -> portrait -> avatar). Verified 100% coverage (434/434 operators, 0 missing) in `data/asset-manifest.json`.
  - Implemented offline thumbnail generator `scripts/data/build-art-thumbs.ts` (`npm run data:thumbs`) creating WebP 480px (q=80, avg 66.1 KB) for all 434 operators in `public/art/thumbs/` (ignored in `.gitignore`).
  - Redesigned `AkOperatorCard`: vertical 3:4 ratio (height 340px), rarity-colored radial background, `object-position: center 15%`, eager loading for top 8 cards.
  - Implemented full-bleed `AkOperatorHero`: transparent header overlay on desktop, dynamic artwork blur ambient background, artwork stage switcher (E0/E1 vs E2) with crossfade animation and URL query sync (`?art=e0|e2`), and full-width key stats bar.
  - Created modal `AkArtViewer` component: fullscreen pointer drag & multi-touch pinch zoom (50%-400%), reset button, keyboard navigation, Esc close, focus trap, and WAI-ARIA accessibility.
  - Aligned `AkOperatorStatsPanel` with Ember Editorial design mockup: 3 parameter cards (Level, Trust, Potential) with `AkStepper` (native spin arrows hidden) and range sliders; top row promotion and module selector; displays branch codes (e.g. `X (Snow Realm Fowlcare Kit)`) and names instead of `ADVANCED`.
  - Enhanced `AkTabs` underline variant with touch-friendly horizontal scrolling (`scrollbar-width: none`) ensuring 100% layout sanity on 360px viewports.
  - Measured production preview performance on Slow 4G (1.6 Mbps, 150ms RTT) and CPU 4x throttling: Catalog LCP 1.95s (< 3s budget), TBT 109ms, Total JS 637 KB, Image transfer 476 KB; Detail TBT 13ms, Total JS 593 KB; documented in `docs/metrics-operators.json`.
  - Updated `docs/design/DEVIATIONS.md` and `docs/known-issues.md` (operator skins deferred until `skin_table`).

- Initialized Nuxt 4 scaffold with TypeScript.
- Configured directory layout: `app/`, `server/`, `shared/`, `data/`, `scripts/`, `tests/unit/`, `tests/e2e/`, `docs/`.
- Configured strict TypeScript in `tsconfig.json` (`strict: true`, `noUncheckedIndexedAccess: true`).
- Connected core modules: `@pinia/nuxt`, `@vueuse/nuxt`, `@nuxt/icon`, `@nuxt/image`, SCSS (`sass`).
- Created `.env.example` with Supabase configuration keys.
- Added minimal layout (`app/layouts/default.vue`) and stub home page (`app/pages/index.vue`).
- Created initial documentation (`docs/architecture.md`, `docs/progress.md`).
- Configured ESLint (flat config via `@nuxt/eslint`) with strict rules (`no-explicit-any`, `no-unused-vars`, `explicit-module-boundary-types`).
- Configured Prettier (`.prettierrc`) integrated with ESLint without conflicts (`eslint-config-prettier`).
- Configured Stylelint (`stylelint-config-standard-scss` + `postcss-html`) enforcing BEM kebab-case class selectors, banning tag selectors and IDs with reset overrides.
- Configured Husky + lint-staged (pre-commit fix & format) and commitlint (`@commitlint/config-conventional` for commit messages).
- Configured npm scripts: `lint`, `lint:fix`, `typecheck`, `format`.
- Pinned Node.js version via `.nvmrc` and `engines` field in `package.json` (Node 22 LTS).
- Configured Vitest + `@nuxt/test-utils` (isolated `node` environment for `shared/`, `nuxt` environment for components).
- Created pure function `shared/utils/clamp.ts` with comprehensive reference unit test in `tests/unit/shared/utils/clamp.test.ts`.
- Configured Playwright (Chromium) with webServer integration and smoke test in `tests/e2e/smoke.spec.ts`.
- Added npm scripts: `test`, `test:watch`, `test:e2e`.
- Configured GitHub Actions CI workflow (`.github/workflows/ci.yml`) for `push` and `pull_request` (quality checks + separate E2E job).
- Added Testing section to `docs/architecture.md`.
- Migrated Vitest configuration to projects (`unit` with Node environment, `nuxt` with happy-dom and `@nuxt/test-utils`).
- Configured Playwright CI webServer to use production build & preview (`npm run build && npm run preview`).
- Integrated `@nuxtjs/i18n` with English (default, prefix-less) and Russian (`/ru` prefix) with cookie detection and persistence.
- Implemented accessible BEM `LanguageSwitcher` component with URL routing and cookie persistence.
- Localized default layout (header, footer disclaimer) and home page using `t('...')` without hardcoded strings.
- Implemented `scripts/check-i18n.ts` and `npm run i18n:check` to enforce locale key parity, covered by unit tests and CI workflow.
- Added E2E tests for language switching, URL prefixing, and preference persistence on reload.
- Improved `LanguageSwitcher` link accessibility: standard links with `lang`, `hreflang`, and `aria-current="true"`.
- Connected `@nuxt/fonts` for self-hosted typography (`Exo 2`, `Inter`, `JetBrains Mono`) with guaranteed Latin and Cyrillic character coverage, font-display swap, and fallback stacks.
- Built SCSS architecture with BEM kebab-case structure: `_tokens.scss` (dark tactical Arknights palette, metrics, z-indexes, breakpoints), `_mixins.scss` (mobile-first `mq`, `cut-corner`, `focus-ring`, `reduced-motion`, `text-truncate`), `_reset.scss` (CSS reset and prefers-reduced-motion overrides), and `main.scss`.
- Created accessible UI primitives in `app/components/ui/` without Nuxt UI: `AkButton` (variants, sizes, loading, cut-corner), `AkPanel` (tactical cut corners, header slot), `AkTabs` (WAI-ARIA keyboard navigation ArrowLeft/Right/Home/End), `AkInput` (label, error states), `AkIcon` (icon wrapper).
- Implemented responsive shell in `app/layouts/default.vue`: sticky header with PRTS branding, desktop navigation, accessible mobile drawer with focus trap/restore, Escape key support, body scroll lock, and localized footer disclaimer.
- Created dev-only design system showcase page (`app/pages/_ui.vue`), excluded from production build and sitemap via `pages:extend` hook.
- Added unit and component tests (`AkButton.test.ts`, `AkTabs.test.ts`, `dev-only-routes.test.ts`) and Playwright responsive E2E tests (360px mobile drawer, 1440px desktop, screenshot generation).
- Implemented Rhodes Island Terminal HUD design system (Design V2) based on reference aesthetics (`docs/design-refs/`):
  - Dark HUD color palette (`#0c0d10`, `#14161a`, `#1a1d22`), accents (Cyan `#00e5ff`, Amber `#ff9800`, Green `#00e676`, Red `#ff1744`), and 1в…вЂ“6в… operator rarity palette.
  - Vector background grid and radial vignette via CSS (`_reset.scss`, 0 KB external assets).
  - Clipped focus ring mixin (`@mixin focus-ring-clipped`) ensuring high-contrast accessible keyboard focus across cut corners.
  - Tactical UI component set without Nuxt UI: `AkPanel`, `AkButton` (with secondary variant and hover sweep), `AkBadge`, `AkStat`, `AkAlert` (responsive mobile stacking), `AkModal` (focus trap, Escape, accessible backdrop, Teleport), `AkDrawer` (tactical HUD drawer with modules DSH-00..SET-06), `AkAvatar` (colored rarity underline and initials fallback), `AkEmptyState`, `AkProgress` (segmented HUD progress bar), `AkInput`, `AkTabs`.
  - Typed demo dashboard data in `shared/data/demo-dashboard.ts`.
  - Interactive `SyncAccountModal` with Yostar email verification, JSON backup import, demo loader, and zero-storage account security advisory.
  - Responsive Dashboard overview page (`app/pages/index.vue`): PRTS tactical status, header Doctor card, account standby alert, 4 stats tiles, Gacha Radar panel with live countdown timer and rate-up operators, Gacha Treasury panel with spark progress, and Promotion Targets panel with tactical empty state.
  - Dev-only component showcase at `app/pages/_ui.vue` (excluded in production).
  - Full localization in `en.json` and `ru.json` with 100% key parity verified by `npm run i18n:check`.
  - Responsive Playwright screenshots captured at 360px, 768px, and 1440px viewports in `test-results/`.
  - Configured dev server isolation: port 3000 strictly reserved for project owner; automated agent runs on port 3001 using isolated `NUXT_BUILD_DIR=.nuxt-agent` via `npm run dev:agent` (`scripts/dev-agent.mjs`), documented in `AGENTS.md`.
- Fixed i18n linked message compilation crash (Code 10: Invalid linked format) triggered by `@` in translation strings; moved non-translatable values to template props and added AST compilation checks to `scripts/check-i18n.ts` with 12 unit tests.
- Added `i18n/i18n.config.ts` with `missing` translation handler logging missing keys to `console.error`.
- Fixed horizontal layout overflows across 1024px, 360px, and 1920px viewports without masking `overflow-x` on html/body:
  - Applied `minmax(0, 1fr)` to all CSS Grid templates (`&__panels-grid`, `&__stats-grid`).
  - Added responsive breakpoint distribution: 1 column on `< md`, 2 columns on `md`вЂ“`xl`, 3 columns on `xl+`.
  - Enforced `min-width: 0`, `flex-shrink: 0`, and `text-overflow: ellipsis` on panels, operator chips, currency bars, and Drawer Doctor profile card.
- Implemented Playwright console/pageerror defense fixture (`tests/e2e/fixtures.ts`) to fail tests on unhandled errors or missing translation keys.
- Implemented UI consistency foundation and central module architecture:
  - Added Section 13 В«Р•РґРёРЅРѕРѕР±СЂР°Р·РёРµ РёРЅС‚РµСЂС„РµР№СЃР°В» to `AGENTS.md`.
  - Created central typed modules registry `app/config/modules.ts` with `APP_MODULES` (`DSH-00`..`SET-06`), icons, routes, status (`ready` | `soon`), and i18n keys.
  - Refactored `app/layouts/default.vue` navigation drawer to build entirely from `APP_MODULES` without markup duplication.
  - Created layout primitive components in `app/components/ui/`: `AkContainer` (size presets `sm`вЂ“`xl`, responsive padding), `AkGrid` (strict `minmax(0, 1fr)` columns, gap presets, responsive presets `panels`/`stats`/`operators`), and `AkPageHeader` (tactical code tag, title, subtitle, watermark, actions slot). Added them to `app/pages/_ui.vue` showcase.
  - Implemented uniform placeholder pages for all registered modules: `planner.vue`, `gacha.vue`, `recruit.vue`, `operators.vue`, `depot.vue`, `settings.vue` with `AkPageHeader`, `AkEmptyState`, and responsive 360px support for loading, error, and empty states.
  - Added unit test suite `tests/unit/config/modules.test.ts` validating uniqueness of id/route/code, regex formatting, lookup helpers, and 100% presence of keys in `en.json` and `ru.json`.
  - Added component tests `AkContainer.test.ts`, `AkGrid.test.ts`, `AkPageHeader.test.ts`. Total 55 unit/component tests passing.
  - Automated `layout-sanity.spec.ts` to traverse all registry routes in EN and RU across 5 viewports (360, 768, 1024, 1440, 1920). Total 86 Playwright E2E tests passing.

- Implemented raw game data sources research, audit documentation, and reproducible fetching pipeline:
  - Audited external repositories and APIs with full findings documented in `docs/data-sources.md`.
  - Identified critical discrepancies: `Kengxxiao/ArknightsGameData` contains only `zh_CN`; Global data is located in `Kengxxiao/ArknightsGameData_YoStar` (`en_US`, `ja_JP`, `ko_KR`). No official Russian localization exists in client data. Active assets are maintained in `yuanyan3060/ArknightsGameResource`.
  - Authored `scripts/data/sources.config.ts` pinning commit SHAs for CN (`17759cc8cdf37388414145d16262a3a06f3ab25e`), EN (`57010cb5b2afea112cae57daa756b58676ba6850`), and assets (`9bf239661e37766fba585806fb9fa67e79bb679e`), with automatic primary (GitHub Raw) and mirror (jsDelivr) resolution.
  - Implemented strict Zod schemas with `.passthrough()` in `scripts/data/schemas/` for all 9 core tables: `character_table`, `skill_table`, `item_table`, `uniequip_table`, `building_data`, `gacha_table`, `stage_table`, `handbook_info_table`, and `char_patch_table`.
  - Built idempotent download script `scripts/data/fetch-raw.ts` (`npm run data:fetch`) with exponential retries, rate-limiting pauses, payload integrity verification, schema validation, and `.cache/raw/` caching.
  - Authored offline mini-fixtures in `tests/fixtures/raw/` and 15 comprehensive unit tests in `tests/unit/data/raw-schemas.test.ts` (0 network calls in tests). Total 70 Vitest unit/component tests passing.

- Implemented typed operator data transformation and normalization pipeline (`feat/data-operators`):
  - Created strict Zod schemas and models in `shared/schemas/operator.ts`: `I18nString`, `OperatorSummary`, `OperatorDetail`, `OperatorSkill`, `OperatorTalent`, `OperatorModule`, `DataMeta`.
  - Implemented pure localized text resolver `resolveI18nString` with fallback chain: `ru` -> `en` -> `zh` and `isMachineTranslation` tracking.
  - Authored deterministic transformation builder `scripts/data/build-operators.ts` (`npm run data:build`):
    - Filter rules: strictly isolates tokens (`token_`, `isToken: true`, `profession: TOKEN`), traps, test characters (`char_500_noone`, `notchar*`), and temporary IS-story dummies without catalog display numbers.
    - Successfully normalizes 434 playable operators (376 Global, 58 CN-only) including Amiya class changes (Guard, Medic).
    - Merges and normalizes localized names, skills, masteries, talents, potentials, and modules (`uniequip_table`).
    - Produces lightweight list index `data/operators-index.json` (197.8 KB uncompressed, ~35 KB gzip), `data/meta.json` (0.3 KB), and 434 individual lazy detail files `data/operators/{id}.json` (18.1 MB total).
  - Added 16 unit tests in `tests/unit/data/build-operators.test.ts` covering filter rules, fallback chains, normalization on fixtures, output determinism, and real generated dataset schema compliance. Total 86 Vitest tests passing.

- Implemented game asset delivery pipeline and resilient visual fallback architecture (`feat/assets`):
  - Authored pure utility `shared/utils/resolveAsset.ts`: returns ordered candidate URLs (primary jsDelivr CDN with pinned commit `9bf239661e37766fba585806fb9fa67e79bb679e`, secondary Statically mirror). Strictly bans direct runtime hotlinking to `prts.wiki` and `raw.githubusercontent.com`.
  - Authored verification script `scripts/data/build-asset-manifest.ts` (`npm run data:assets`) generating `data/asset-manifest.json`: verified 434 operators (431 with available avatars, 3 CN-only variants handled gracefully by fallback).
  - Enhanced `AkAvatar.vue` UI primitive: uses `resolveAsset`, sets explicit `width` and `height` dimensions preventing layout shifts (CLS), sets `loading="lazy"` and `decoding="async"`, cycles through CDN candidates on image error, and cleanly falls back to tactical initials over rarity color background.
  - Configured `@nuxt/image` in `nuxt.config.ts` with `provider: 'none'` and external CDN domains, protecting against Vercel Free Plan image transformation quota exhaustion (0/1,000 monthly usage).
  - Authored comprehensive documentation in `docs/assets.md` covering CDN hierarchy, Vercel quotas, asset registration guide, and intellectual property disclaimer.
  - Added unit test suite `tests/unit/shared/resolveAsset.test.ts` (9 tests) and updated component tests `tests/unit/components/ui/AkAvatar.test.ts` (6 tests). Total 97 Vitest tests passing.

- Implemented Operator Catalog wiki module (`feat/operators-list`):
  - Created `/operators` page with SSR/prerender SEO, Schema.org `ItemList`, and `@nuxtjs/sitemap` integration (excluding dev `/_ui` route).
  - Authored pure filtering, sorting, and URL query serialization utilities in `shared/utils/operatorFilters.ts` with unit tests (20 tests).
  - Authored `AkOperatorCard.vue` UI component featuring rarity stripe, avatar, localized name, class, subclass, stars, and CN-exclusive badge.
  - Authored `AkOperatorFilters.vue` component with fuzzy punctuation-stripped search, class toggles, rarity chips, subclass & faction selects, and Global/CN server switch.
  - Implemented high-performance batch chunking (36 initial items + infinite scroll observer and accessible fallback button) ensuring smooth interaction with 400+ operators.
  - Added live results counter (`aria-live="polite"`), comprehensive keyboard accessibility, and standard loading (skeletons), empty, and error states.
  - Created operator detail page stub (`/operators/[id]`) with `AkPageHeader`, avatar portrait, and metadata grid.
  - Authored component tests (`AkOperatorCard`, `AkOperatorFilters`), unit tests, and Playwright E2E suite (`tests/e2e/operators.spec.ts`) validating search, multi-select, server toggle, URL restoration, empty state, and layout sanity on 5 breakpoints. Total 126 Vitest tests and 93 Playwright tests passing.

- Audited routes, live CDN asset delivery, Amiya class-change mappings, and visual DOM rendering (`fix/audit-batch2`):
  - Route audit: confirmed `pages/operators.vue` stub is removed and routing functions cleanly through `operators/index.vue` and `operators/[id].vue`. Added E2E tests validating direct access to `/operators/{id}` loads operator detail view, not catalog.
  - Live asset verification: authored `scripts/data/verify-assets.ts` (`npm run data:verify-assets`) testing 60 operators (all rarities 1в…вЂ“6в…, 3 Amiya classes, CN operators). Validated 100% success rate on jsDelivr (avg 165ms) and Statically (avg 740ms) using real HTTP GET byte delivery.
  - Amiya class change mapping: audited `yuanyan3060/ArknightsGameResource@9bf239661e37766fba585806fb9fa67e79bb679e` repository tree. Added explicit mappings in `shared/utils/resolveAsset.ts` for Medic Amiya avatar (`char_1037_amiya3_2`) and Guard/Medic portrait variants (`'2'`). Unit tests passing in `tests/unit/shared/resolveAsset.test.ts`.
  - Manifest pipeline: updated `scripts/data/build-asset-manifest.ts` with real HTTP GET validation, concurrency throttling (10 workers), and `source: 'http' | 'tree'`. Re-generated `data/asset-manifest.json` achieving 434/434 (100%) verified avatars.
  - Visual DOM audit: authored `tests/e2e/audit-assets-dom.spec.ts` on port 3001. Confirmed `naturalWidth > 0` for all rendered `<img>` elements, captured responsive screenshots `docs/screenshots/operators-360.png` and `docs/screenshots/operators-1440.png`, and traversed full catalog (376 operators) with 0 fallbacks (`fallbackRatio = 0.0%`).

- Implemented calculation constants, item registry, crafting recipes, module combat stats, and referential integrity validator (`feat/data-constants`):
  - Updated data fetching pipeline: added `gamedata_const.json` and `battle_equip_table.json` (CN & EN) to `sources.config.ts`, `fetch-raw.ts`, and Zod schemas with `.passthrough()`. Added offline test fixtures and unit tests in `tests/unit/data/raw-schemas.test.ts` (17 tests passing, 0 network calls).
  - Implemented `scripts/data/build-constants.ts` producing `data/constants.json` (75.7 KB): rarity caps (`maxLevel`), EXP thresholds (`characterExpMap`), leveling costs (`characterUpgradeCostMap`), elite promotion LMD (`evolveGoldCost`), skill mastery costs (`masteryCost`), EXP cards (`expItems`), and PRTS battle terms (`termDescriptionDict` with 147 terms and i18n descriptions).
  - Implemented `scripts/data/build-items.ts` producing `data/items.json` (244.0 KB, 848 planner items): classified by table properties into types (`material`: 782, `currency`: 37, `chip`: 16, `chip_pack`: 8, `exp_card`: 4, `catalyst`: 1), with `sortId`, `iconId`, and calculation flags (`canDrop`, `canCraft`, `isModuleToken`).
  - Implemented `scripts/data/build-recipes.ts` producing `data/recipes.json` (100.3 KB, 74 recipes: 66 workshop formulas + 8 factory dualchip formulas) with `extraOutcome` drop chances and costs.
  - Dependency graph and cycle analysis: synthesis material promotion, skill books, building materials, and factory dualchips form a strict DAG with 0 cycles. Workshop chip conversions contain exactly 8 pairwise cycles (3:2 reciprocal conversion between class pairs) verified by tests in `tests/unit/data/recipes.test.ts`.
  - Enriched operator details in `scripts/data/build-operators.ts`: integrated module combat progression (`battle_equip_table`) including stage attribute blackboards, trait/talent candidates, and unlock/upgrade costs. Evaluated 434 operators: 388 have modules (891 total module entries, 503 advanced combat modules, 388 base mission entries).
  - Documented dataset specifications and schemas in `docs/data-formats.md`.
  - Built referential integrity validator `scripts/data/validate-data.ts` (`npm run data:validate`) and integrated it into `.github/workflows/ci.yml`: verified 22,426 item references, 956 skill references, and 891 module references across all 434 operators and recipes with 0 violations.

- Removed language switcher from navigation header (`refactor/remove-nav-lang-switcher`):
  - Removed `<LayoutLanguageSwitcher />` from `app/layouts/default.vue` header actions. English remains the active default locale (`en`).
  - Preserved `LanguageSwitcher.vue` component and unit tests for subsequent integration into the Settings page (`/settings`).
  - Updated E2E tests (`tests/e2e/i18n.spec.ts`) asserting language switcher absence in header and validating direct localized routing (`/ru`).

- Implemented server availability flags, recipe kinds, and pure stats calculation core (`feat/stats-core`):
  - Server availability flags: added `servers: ('cn' | 'global')[]` to `GameItem` and `OperatorModule`. Identified 92 CN-only items (756 Global) and 168 CN-only modules (723 Global). Updated schemas, data builders, and validator.
  - Recipe classification: added `kind: 'synthesis' | 'conversion' | 'manufacture'` to `CraftRecipe`. Validated strict DAG on non-conversion formulas and verified exact 8 reciprocal chip cycles on conversion formulas.
  - Operator Stats Core: created pure calculation engine in `shared/utils/stats/` (`calculateStats.ts`, `types.ts`). Implemented linear interpolation across keyframes, trust scaling (0вЂ“100%), potential ranks (1вЂ“6), module combat stat bonuses (stages 1вЂ“3), and breakdown by sources.
  - Benchmark validation: pinned 5 benchmark operators (SilverAsh, Eyjafjalla, Kal'tsit, Myrtle, Texas) in unit tests matching PRTS / Terra Wiki data.
  - Documented engine and mathematical equations in `docs/stats.md`.

### 2026-10-13: Server model change and data freshness audit (`chore/data-freshness-audit`)

- Removed the server switcher and "CN only" badges from the operators catalog and module panel; the catalog lists all operators and ignores `?server=`. `servers` fields in data are untouched.
- Settings: "Default server" replaced by "Drop data server" (CN / Global, default CN, `arkcalc_drop_data_server`); affects only future farming pages (Penguin Stats US/CN).
- Freshness audit (no data changes): EN repo is ~47.7 weeks behind (last commit 2025-11-13), CN repo ~0.7 weeks. 35 of 411 Global operators lack EN text. Details in `docs/data-sources.md` ("Freshness audit").
- Deviation recorded in `docs/design/DEVIATIONS.md` (no server switcher).

## In progress

- Implemented rich text parser, blackboard interpolation, and accessible AkRichText component (`feat/rich-text`):
  - Audited full game dataset across 29,324 active descriptions in `data/operators/*.json` via `scripts/data/scan-rich-text.ts`. Documented all 5 highlight tags (`ba.vup`, `ba.rem`, `ba.talpu`, `ba.kw`, `ba.vdown`), 60 unique battle term tags (100% matched against `constants.json`), and placeholder formats in `docs/rich-text.md`.
  - Authored pure, zero-HTML parser `shared/utils/richText/` with typed AST schema (`RichTextNode`, `text`, `break`, `highlight`, `term`):
    - Blackboard interpolation (`resolveBlackboardValue`) with formatters (`0%`, `0.0%`, `0`, `0.0`, default raw).
    - Resilient parser handling unclosed tags, nested markup, unknown tags/keys (graceful fallback with console warning), and literal angle brackets (`<Substitute>`, `<ж›їиє«>`).
  - Authored accessible UI component `AkRichText.vue` (`app/components/ui/AkRichText.vue`) rendering AST nodes without `v-html`:
    - Themed highlights with Arknights tactical colors (Cyan, Red, Amber, Green, Gold).
    - Accessible popover for terms: `role="button"`, `tabindex="0"`, `aria-expanded`, keyboard support (`Enter`, `Space`, `Escape`), touch/click toggle, and outside click dismiss.
  - Added rich text showcase section to `app/pages/_ui.vue` demonstrating skill interpolations, tactical terms, and nested highlights.
- Audited operator stats calculation benchmarks, boundary validation, and attack speed interval scaling (`chore/stats-audit`):
  - Audited benchmarks for SilverAsh, Eyjafjalla, Kal'tsit, Myrtle, and Texas against live reference databases (PRTS Wiki and Fandom Arknights Wiki) on 2026-10-12 with cited URLs and verified breakdowns.
  - Documented trust scaling to favorKeyFrames (0-100% attribute bonuses) and elite promotion limits by operator rarity (1в…-2в… max E0, 3в… max E1, 4в…-6в… max E2).
  - Enforced strict validation: out-of-range levels or unavailable elite promotions throw explicit descriptive errors instead of silent clamping.
  - Implemented Attack Speed (ASPD) modifier parsing from potentials (`ASPD +X`, `Attack Speed +X`, `ж”»е‡»йЂџеє¦+X`) and modules (`stStats.attack_speed`), calculating effective attack interval `(baseAttackTime * 100) / (100 + totalAttackSpeed)`.
  - Added unit test cases for 1в… and 3в… phase boundaries, level validation, ASPD modifiers, and effective attack intervals.
  - Updated `docs/stats.md` with complete audit table, URL citations, and formulas.

- Implemented comprehensive operator detail page and lazy per-operator chunk architecture (`feat/operator-detail`):
  - Isomorphic lazy operator loader `useOperatorDetail` via dynamic imports (`data/operators/${id}.json`) and Nuxt `useAsyncData`, ensuring 0 KB bundle bloat for unvisited operators.
  - Full operator page `/operators/[id]` with SSR/prerender SEO, Schema.org `Person` entity metadata, and all 434 operator paths in EN (`/operators/[id]`) and RU (`/ru/operators/[id]`) included in sitemap.
  - UI components built strictly with BEM kebab-case without Nuxt UI:
    - `AkOperatorPortrait`: responsive artwork frame with E0/E1 vs E2 variant switching and multi-CDN fallback.
    - `AkOperatorStatsPanel`: interactive controls (elite capped by rarity, level slider/input, trust 0-100%, potentials 1-6, module stages 1-3), full stats table with calculated HP/ATK/DEF/RES/Cost/Block/ASPD and breakdown badges.
    - `AkOperatorSkillsPanel`: interactive levels 1-7 and Masteries M1-M3, SP recovery badges, duration telemetry, and descriptions rendered via `AkRichText` with blackboard interpolation.
    - `AkOperatorTalentsPanel`: talent candidate progression with elite/potential unlock condition badges and descriptions via `AkRichText`.
    - `AkOperatorModulesPanel`: stages 1-3 selector, trait/talent stat and text upgrades via `AkRichText`, and material unlock costs with `AkAvatar`.
    - `AkOperatorInfoPanel`: tactical personnel dossier grid (illustrator, VA, code, faction, tags, lore assignment & profile notes).
  - Bidirectional URL query synchronization (`tab`, `elite`, `level`, `trust`, `pot`, `mod`, `stage`), allowing direct bookmarking and link sharing without reloading.
  - Amber banner notification for CN-exclusive operators (`servers: ['cn']`).
  - Tactical empty state 404 with back-to-catalog button for unknown IDs.
  - Fixed client hydration timing via lifecycle hooks in `app/plugins/hydration.client.ts`.
  - Implemented full Arknights PRTS Terminal HUD dark theme overhaul across all pages and components (`feat/arknights-design-overhaul`):
  - Refactored core styling and design tokens (`_tokens.scss`, `_mixins.scss`, `_reset.scss`):
    - Dark tactical PRTS palette: deep base (`#08090c`), surface (`#101217`), elevated panels (`#16181f`), card background (`#12141a`), high-contrast borders (`#262b35`), muted text (`#758092`).
    - Neon tactical accents with subtle glow effects: Cyan (`#00f0ff`), Amber (`#f39000`), Green (`#00e676`), Red (`#ff2a4d`), Gold (`#ffd54f`).
    - Authentic Rhodes Island styling mixins: `@mixin hazard-stripes`, `@mixin neon-glow`, `@mixin tech-scrollbar`, cut-corner Chamfer clips on buttons, chips, panels, modals, and avatar badges.
    - Vector HUD grid and radial dark vignette background in pure CSS.
  - Complete tactical overhaul of base UI primitives in `app/components/ui/` (no Nuxt UI):
    - `AkButton`: Chamfer cut-corners (4px/6px), tactile active response, `warning` amber variant, glowing hover border.
    - `AkPanel`: Corner reticle brackets `::before`/`::after` (`[ + ]`), custom colored indicator lines (`lineColor`), technical header tags.
    - `AkBadge`: 4px cut-corner polygon, glowing dot indicators (`dot` prop).
    - `AkTabs`: Rhodes Island personnel dossier tab design with Chamfer cut-corner tab heads and neon indicator lines.
    - `AkInput`: Cut-corner technical input box with neon cyan focus ring and prefix/suffix slots.
    - `AkPageHeader`: PRTS terminal page header with technical mark `в–  `, code tags, watermarks, and neon cyan 64px indicator bar.
    - `AkStat`: Digital instrument tile with gradient surface, cut corner, and glowing technical monospace metrics.
    - `AkAlert`: Hazard-striped tactical status box with Chamfer clip and badge slot.
    - `AkProgress`: High-tech segmented progress bar with neon track glow.
    - `AkEmptyState`: PRTS targeting reticle icon with crosshair indicators and technical monospace subtitles.
    - `AkModal`: Tactical window overlay with Chamfer clip, header strip, and keyboard accessibility.
    - `AkDrawer`: Tactical navigation drawer with PRTS kernel status badge and cut-corner menu items.
  - Redesigned shell and layout (`app/layouts/default.vue`):
    - Top 2px neon cyan indicator rail, PRTS logo badge, online Doctor status chip (`SYS // OK`).
    - Redesigned `SyncAccountModal` with Chamfer-clipped region selector buttons and warning banners.
  - Overhauled all application pages and views:
    - Dashboard (`app/pages/index.vue`): PRTS telemetry header, cut-corner banner cards, countdown tiles with glowing amber digits, and tactical currency bars.
    - Operators catalog (`app/pages/operators/index.vue`): Chamfer-clipped filter panel, cut-corner class/rarity chips, tactical operator cards with rarity stars and cut-corner frames, animated skeleton placeholders.
    - Operator detail (`app/pages/operators/[id].vue` and all panels): cut-corner portrait frame with E0/E2 switcher, Chamfer-clipped stats/skill/talent/module cards, rich text tags styled with tactical neon highlights.
    - Feature stubs (`depot.vue`, `gacha.vue`, `planner.vue`, `recruit.vue`, `settings.vue`): Chamfer-clipped 12px panels with pulsing PRTS radar loaders.
    - Design showcase (`app/pages/_ui.vue`): updated with warning button variant and all refreshed components.
  - Verified 100% test passing: 171 Vitest unit tests, 104 Playwright E2E tests, zero ESLint/Stylelint warnings, and clean production build.

- Audited operator detail page and removed test-only runtime artifact (`chore/audit-detail-page`):
  - Verified benchmarks for all 5 reference operators (SilverAsh, Eyjafjalla, Kal'tsit, Myrtle, Texas) via live web requests in the current session against Fandom, Gamewith, and PRTS Wiki databases with 100% agreement.
  - Measured mobile performance profile on `/operators/char_172_svrash` (FCP 168ms, LCP 1080ms, TBT 0ms) and `/operators/char_151_myrtle` (FCP 168ms, LCP 168ms, TBT 0ms).
  - Removed `app/plugins/hydration.client.ts` which injected a test-only `data-hydrated="true"` DOM attribute; migrated test waiting logic in `tests/e2e/fixtures.ts` to standard public DOM readiness checks (`#__nuxt` selector and `domcontentloaded` state).
  - Created `docs/known-issues.md` to track non-blocking deferred items per `AGENTS.md`.

- Component-level stats audit and chunk telemetry audit (`chore/audit-fixes`):
  - Completed component-by-component live audit for all 5 reference operators (SilverAsh, Eyjafjalla, Kal'tsit, Myrtle, Texas) against `arknights.wiki.gg` and `prts.wiki` (checked 2026-10-12): base stats on level/phase, Trust 100%, Potentials 1вЂ“6, and Module Stage 3.
  - Documented full component breakdown table in `docs/stats.md`, showing how the calculation engine dynamically sums verified parts into total stats.
  - Clarified subclass module abbreviations (`uniequip_table.json` and `battle_equip_table.json`): `SOL` (Soldier/Pioneer Vanguard, e.g. Texas `SOL-Y`), `BEA` (Bearer/Standard Bearer, e.g. Myrtle `BEA-X`), `LOR` (Lord Guard, e.g. SilverAsh `LOR-X`), `CCR` (Core Caster, e.g. Eyjafjalla `CCR-X`/`CCR-Y`), `PHY` (Physician Medic, e.g. Kal'tsit `PHY-X`).
  - Audited operator chunk transfer and bundle telemetry: client-side chunks (`BpdH-CFf.js` for SilverAsh, `D7HbWlUc.js` for Myrtle, `BNpv6iik.js` for Logos) compress to 6вЂ“13 KB over the wire via Vite tree-shaking, compared to 40вЂ“88 KB raw JSON.
  - Verified simulated mobile network profile (Fast 3G/Slow 4G + CPU 4x): FCP ~1.9s, DomContentLoaded ~2.1s on warm navigation, 0 script leaks.

- Leveling EXP & promotion material requirements planner core (`feat/planner-core`):
  - Created pure TypeScript planner core in `shared/utils/planner/`:
    - `types.ts`: typed models & Zod schemas (`OperatorState`, `CostCategoryBreakdown`, `CalculatedCost`, `ExpCardPlan`).
    - `calculateCost.ts`: computes exact required LMD, EXP, and items across Elite promotions (with in-game level reset to 1), common skill ranks (1-7), skill masteries (M1-M3), and module stages (0-3).
    - `planExpCards.ts`: optimal battle record card converter (Strategic, Tactical, Frontline, Drill) with `min_cards` greedy algorithm and `min_waste` bounded search.
    - `sumCosts.ts`: aggregated cost calculator for combining multi-operator rosters.
  - Documented complete architecture, formulas, and verified benchmarks in `docs/planner.md`.
  - Added 15 comprehensive unit tests in `tests/unit/shared/planner/planner.test.ts` verifying boundary validation, zero cost on identical states, arithmetic benchmarks (e.g. 6* SilverAsh E0L1->E2L90 = 1,111,400 EXP and 1,334,796 LMD), monotonicity, and additivity.

- Design Foundation: Ember Editorial direction C implementation (`feat/design-foundation`):
  - Self-hosted typography via `@nuxt/fonts`: configured `Unbounded` (500, 800) and `Golos Text` (400, 600) with full Latin & Cyrillic character subsets, font-display swap, removing Exo 2, Inter, and JetBrains Mono.
  - Replaced design tokens (`_tokens.scss`) with authentic Ember Editorial palette:
    - Page background `#0e0a09` with radial glow `radial-gradient(ellipse at 80% 0, #2a1510 0, #0e0a09 55%)`.
    - Surface `#17110f` (`.pn`), deep input/cell surface `#0e0a09`, borders (`rgba(232,221,211,.08)`, `.12`, `.18`).
    - Primary Ember accent `#ff6a3d`, Ember light `#ff8a5c`, Amber `#ff9d2b` (6в…, warnings), Success `#8fd19e`, Gold accent text `#ffd9a8`.
    - Flat 0вЂ“2px shapes, removed legacy `clip-path` (chamfer/cut-corner) and skew transforms.
  - Rewrote UI primitives in `app/components/ui/` to match HTML mockups:
    - `AkButton`: variants `primary` (Ember fill with dark text), `outline`, `gold-outline`, `danger`, `ghost`.
    - `AkPanel`: clean `.pn` surface without reticle corners.
    - `AkBadge`: flat border badges with rarity colors.
    - `AkStat`: 32px `Unbounded` 800 value + uppercase `Golos Text` label.
    - `AkTabs`: `buttons` (Ember active fill) and `underline` variants with full WAI-ARIA keyboard support.
    - `AkInput`: deep background `#0e0a09` with subtle border and gold focus outline.
    - `AkProgress`: Ember progress bar without borders.
    - `AkAlert`: Amber warning background and borders per DESIGN.md.
    - `AkEmptyState`: dashed border state per DESIGN.md.
    - `AkModal`: 4px Ember left accent bar with clean dialog panel and focus trap.
    - `AkDrawer`: dark panel with accessible navigation.
  - Added new design system components:
    - `AkChip`: toggleable tag buttons (active Ember `#ff6a3d`).
    - `AkSegmented`: segmented control buttons (language, server switchers).
    - `AkStepper`: numeric stepper with `в€’` and `+` buttons, hidden native spinners, keyboard `ArrowUp`/`ArrowDown` support, and accessible focus.
  - Updated showcase page `app/pages/_ui.vue` with all primitives and live interactive demonstrations.
  - Added unit test suites for `AkChip`, `AkSegmented`, `AkStepper` (30 test files, 198 Vitest tests passing).
  - Validated zero horizontal scroll across all breakpoints (360px up to 1920px) on EN and RU across all routes (72/72 passing).
  - Captured responsive Playwright screenshots on 360px and 1440px viewports (`test-results/ui-showcase-360.png`, `test-results/ui-showcase-1440.png`).
  - All 104 Playwright E2E tests, Stylelint, ESLint, TypeScript, i18n checks passing.

- Design System Icons & Asset Verification (`feat/design-icons`):
  - Pre-step:
    - Realigned rarity tokens strictly to `docs/design/DESIGN.md`: 6в… `#ff9d2b`, 5в… `#ffd54f`, 4в… `#9b6bd6`, 3в… `#6fa3e0`, 2в… `#7fc48a`, 1в… `#8a8a8a`. Ember `#ff6a3d` reserved exclusively for primary action, active state, selected chips, sliders, and progress.
    - Replaced cyan `#2bd4b8` with design mockup tokens.
    - Created `docs/design/DEVIATIONS.md` documenting differences between HTML mockups and project tokens.
    - Added `docs/screenshots/*` to `.gitignore` and removed screenshots from git tracking.
    - Documented all components using temporary no-op mixins in `docs/known-issues.md`.
  - Icon components & asset resolution:
    - Updated `AkAvatar`: supported sizes 44, 48, 52, 56, 64, 84px with 3px rarity underline, initials fallback, and explicit dimensions preventing CLS.
    - Implemented `AkItemIcon`: tier borders (T1вЂ“T5), count badge, fallback state, and custom sizes.
    - Implemented `AkSkillIcon`: circular 48px badge with gold border, skill rank (1вЂ“7) or mastery badge (M1вЂ“M3), and fallback state.
    - Implemented `AkModuleIcon`: diamond shape with ember border, module stage badge (1вЂ“3), and fallback state.
    - Extended `resolveAsset` to support `item` (with `iconId`), `skill` (with `iconId` and `skill_icon_` prefix), and `equip` (mapped to Aceship Arknight-Images repository with initial badge mapping).
    - Executed live CDN audit of 61 items, 60 skills, and 60 modules via `scripts/data/verify-new-assets.ts`: 100.0% availability on both jsDelivr and Statically CDNs; recorded in `data/new-assets-verification-report.json` and documented in `docs/assets.md`.
    - Added comprehensive unit test suites: `AkAvatar.test.ts` (7 tests), `AkItemIcon.test.ts` (7 tests), `AkSkillIcon.test.ts` (5 tests), `AkModuleIcon.test.ts` (5 tests), and updated `resolveAsset.test.ts` (12 tests) вЂ” 33 files, 218 Vitest tests passing.
    - Updated `app/pages/_ui.vue` showcase with live interactive demonstrations of avatar sizes, items, skills, and modules.

- Design System Shell & Navigation Foundation (`feat/design-shell`):
  - Pre-step:
    - Item tiers T1вЂ“T5: added dedicated SCSS tokens in `_tokens.scss` (`T1 #8a8a8a, T2 #7fc48a, T3 #6fa3e0, T4 #a97be0, T5 #e0b44a`) per `docs/design/DESIGN.md`, decoupled from operator rarity tokens; connected to `AkItemIcon`.
    - Icons: aligned `AkSkillIcon` (2px solid `#ffd9a8` border) and `AkModuleIcon` (48px diamond, solid `#ff6a3d` border) with `planner.html` mockups.
    - Executed full repository git-tree audit across all 848 items, 900 skills, and 891 modules via `scripts/data/build-asset-manifest.ts`:
      - Items: 848/848 (100.0%, 0 missing on `yuanyan3060/ArknightsGameResource`).
      - Skills: 900/900 (100.0%, 0 missing on `yuanyan3060/ArknightsGameResource`).
      - Modules: connected fallback upstream repository `fexli/ArknightsResource` to cover 259 modules added after Aceship commit 01.05.2024, achieving 891/891 (100.0%) total coverage.
      - Saved manifest to `data/asset-manifest.json` (`source: 'tree'`) and updated `docs/assets.md`.
  - Application Shell & Settings (`feat/design-shell`):
    - `AkHeader`: logo `ARKCALC`, desktop horizontal navigation from `app/config/modules.ts`, dedicated right link to `Settings`, mobile drawer with focus trap, removed language switcher from header.
    - Layout: updated `app/layouts/default.vue` to use `AkHeader` and Ember Editorial radial gradient background with footer disclaimer.
    - Settings page (`/settings`, module `SET-06`, status `ready`):
      - Language switcher: English / Р СѓСЃСЃРєРёР№ with cookie and URL persistence.
      - Default server: Global / CN selector persisted via `useSettingsStore` (`useLocalStorage('arkcalc_default_server', 'global')`) influencing operator catalog defaults.
      - Account & Local Data: UI stubs for account sync, export JSON backup, import backup, and reset local data.
      - Game data version: dynamic telemetry display from `data/meta.json` (commit hash, build date, total/global/CN operator counts).
      - About: project disclaimer and link to open-source repository.
    - `SyncAccountModal`: styled according to `sync-modal.html` with 4px left Ember accent bar, unofficial login advisory alert, tabbed navigation (Yostar email code / Import JSON / Demo data), server selector buttons (EN/JP/KR/CN), and 6-digit verification code input.
    - Dashboard page (`/`): styled according to `dashboard.html` with hero banner (`radial-gradient`), 4 metric cards (`PULLS`, `SPARK`, `ACTIVE PLANS`, `SERVER`), and two columns (`Next headhunting` with countdown timer, `Your plans` with empty state).
    - Testing & Quality:
      - Added unit tests: `tests/unit/stores/settings.test.ts`, `tests/unit/components/ui/AkHeader.test.ts`, `tests/unit/pages/settings.test.ts`. Total 35 test files, 223 Vitest tests passing.
      - Updated E2E tests: `tests/e2e/i18n.spec.ts` (language change verified via `/settings`), `tests/e2e/layout-sanity.spec.ts` (all 14 routes and 5 viewports passing, 0 horizontal overflow), `tests/e2e/responsive.spec.ts`, `tests/e2e/smoke.spec.ts`. All 105 Playwright tests passing.
      - Verified `lint`, `stylelint`, `format:check`, `typecheck`, `i18n:check`, `data:validate`, `test`, `test:e2e`, and `build`.

- Operators Catalog & Detail Page Redesign (`feat/design-operators`):
  - Pre-step (`fix: header nav and registry per design spec`):
    - Added Farming module (`FRM-07`, `/farming`, status `soon`) in `app/config/modules.ts` with strict mockup order: Home, Operators, Planner, Depot, Farming, Recruit, Gacha, Settings.
    - Added short i18n keys `nav.home`, `nav.operators`, `nav.planner`, `nav.depot`, `nav.farming`, `nav.recruit`, `nav.gacha`, `nav.settings` in `en.json` and `ru.json`.
    - Removed "Coming soon" badge from desktop header (dimmed link color); badge preserved in mobile drawer and farming stub page.
    - Header right group: aligned `Settings` link and `Sync` button in one line (`height: 36px`, `gap: 16px`, `align-items: center`), zero text shift on active/hover. Verified with Playwright screenshots on 1440px, 1024px, and 360px drawer.
    - Upstream assets: pinned git tree commit SHAs for all 3 resource repositories in `scripts/data/sources.config.ts`, documented in `docs/assets.md` with dates and licenses, created asset mirroring tool `scripts/data/mirror-assets.ts`.
  - Operator Catalog (`/operators`):
    - Redesigned card `AkOperatorCard.vue` based on `operators.html`: 250px vertical portrait art (`resolveAsset('portrait')` with avatar fallback), rarity radial gradient, bold operator name, code badge, and 3px bottom rarity color line.
    - Added mockup-spec dashed "Show more" tile in operator grid (`AkGrid`), infinite scroll sentinel, and reactive count.
    - Redesigned `AkOperatorFilters.vue`: `AkChip` class chips, rarity filter, search field, server toggle (`Global` / `CN All`), and sort selector.
    - Responsive states: loading skeletons, empty state, and error alert.
  - Operator Detail Page (`/operators/[id]`):
    - Redesigned according to `operator-detail.html`:
      - Hero section: warm radial gradient background, Back to list button, tactical uppercase meta string (`6в… GUARD / LORD / KARLAN`), large operator heading (up to 68px clamp), and full portrait with E0/E1 vs E2 variant selector.
      - Key stats section: overlapping top card with large `Unbounded 800` figures for HP, ATK (ember highlight), DEF, and RES calculated reactively via calculation core.
      - Interactive tabs (`AkTabs`): Stats, Skills, Talents, Modules, Info.
      - Panel integration: `AkOperatorSkillsPanel.vue` (using `AkSkillIcon` and `AkItemIcon`), `AkOperatorModulesPanel.vue` (using `AkModuleIcon` and `AkItemIcon`), `AkOperatorTalentsPanel.vue`, `AkOperatorInfoPanel.vue`, `AkOperatorStatsPanel.vue` with sliders/steppers.
      - CN exclusive banner notice for CN-only operators.
  - Mixin Cleanup:
    - Permanently eliminated obsolete no-op mixins (`cut-corner`, `focus-ring-clipped`, `hazard-stripes`, `neon-glow`) from `_mixins.scss` and all component usages.
  - Performance & Visual Audit:
    - Captured Playwright screenshots across 16 combinations (360, 768, 1440, 1920 viewports in EN and RU) for both `/operators` and `/operators/char_172_svrash` in `docs/screenshots/`.
    - Slow 4G + 4x CPU slowdown metrics recorded in `docs/metrics-operators.json`:
      - `/operators`: LCP 0ms, TBT 0ms, script size 3.39 MB.
      - `/operators/char_172_svrash`: LCP 0ms, TBT 0ms, script size 6.16 MB.
  - Quality verification:
    - 226 Vitest unit tests passing (100%).
    - 123 Playwright E2E tests passing (100%).
    - `lint`, `stylelint`, `format:check`, `typecheck`, `i18n:check`, `data:validate`, `build` all clean (0 errors).

### 2026-10-13: Server model change and data freshness audit (`chore/data-freshness-audit`)

- Removed the server switcher and "CN only" badges from the operators catalog and module panel; the catalog lists all operators and ignores `?server=`. `servers` fields in data are untouched.
- Settings: "Default server" replaced by "Drop data server" (CN / Global, default CN, `arkcalc_drop_data_server`); affects only future farming pages (Penguin Stats US/CN).
- Freshness audit (no data changes): EN repo is ~47.7 weeks behind (last commit 2025-11-13), CN repo ~0.7 weeks. 35 of 411 Global operators lack EN text. Details in `docs/data-sources.md` ("Freshness audit").
- Deviation recorded in `docs/design/DEVIATIONS.md` (no server switcher).

### 2026-10-13: Operator detail hero density, stats breakdown and asset delivery (`fix/operator-hero-density`)

- Hero Density & Viewport Sanity:
  - Desktop hero height constrained to `clamp(420px, 56vh, 540px)` according to `operator-detail.html`.
  - Guaranteed first-screen visibility: at 1440x900 and 1920x1080 viewports, the hero banner, key stats bar, and tabs list (`.ak-tabs__list`) are fully in view without scrolling.
  - Mobile layout (360px): vertical stack with 380px art on top, stage toggle, and title + meta chips underneath without overlap.
  - Heading scaled via `clamp(32px, 4vw, 64px)` with `line-height: 1.05`, up to 2 lines, `overflow-wrap: break-word`.
- Stats Breakdown Table:
  - Eliminated duplicate stats grid.
  - Added clean BEM stats breakdown table: HP, ATK, DEF, RES, DP cost, Block, Interval, Redeploy x Base, Trust, Potential, Module, Total.
  - Responsive cards on mobile without horizontal scrollbars.
  - 4-card desktop control panel (from 1024px): Elite (`AkSegmented`), Level, Trust, Potential with steppers and sliders.
  - Elite toggle synchronized with hero art (E0/E1 <-> E2) unless manual art was picked; URL query synced.
- CDN Asset Infrastructure & WebP Delivery:
  - Created public asset repository [`Migetsu/arkcalc-assets`](https://github.com/Migetsu/arkcalc-assets) on GitHub, pinned at commit `e8031f907867066f1c76669f8ca3712f19de81b5`.
  - Updated `scripts/data/build-art-thumbs.ts` to generate both 480px thumbnails (average 66.1 KB) and 1280px hero copies (average 180.9 KB, within 150-250 KB target) for all 434 operators (with portrait fallback for low rarity / robot units).
  - WebP delivery verified live via jsDelivr CDN (`200 OK`, `Cache-Control: public, max-age=31536000, immutable`).
  - Added preload and `fetchpriority="high"` for hero image. Full-res original loaded only inside modal `AkArtViewer`.
  - Documented asset update and disaster recovery procedures in `docs/assets.md` and `docs/data-update.md`.
- Performance & Visual Audit:
  - Performance metrics recorded in `docs/metrics-operators.json` on production build under Slow 4G + 4x CPU slowdown:
    - Angelina the Mellow Wish: LCP 1.95s, TBT 6ms, Images 559 KB.
    - SilverAsh: LCP 2.05s, TBT 66ms, Images 326 KB.
    - Aak: LCP 1.99s, TBT 7ms, Images 331 KB.
  - Screenshots captured across 1440x900, 1920x1080 (first screen and full page), and 360x800 for Angelina, SilverAsh, and Aak in `docs/screenshots/`.
- Quality Verification:
  - 233 unit tests passing in Vitest (100%).
  - 10 E2E tests in `tests/e2e/operator-detail.spec.ts` passing (100%).
  - All linters, type checks, formats, and builds clean.

### 2026-10-21: Weekly game data sync workflow (Task 30, `chore/data-cron`)

- Added `scripts/data/update-sources.ts` and the `npm run data:pins` script (`jiti`, no new dependencies): it resolves the latest `main` commit of `SanityGoneAK/arknights-gamedata` through the GitHub API, validates the SHA against `^[0-9a-f]{40}$`, and rewrites `sources.cn.commit` / `sources.en.commit` in `scripts/data/sources.config.ts` idempotently. Pinned asset repositories are untouched. `--dry-run` prints the old and new SHAs and writes nothing; an unreachable API, an unexpected payload or a malformed SHA exits non-zero.
- Added `.github/workflows/update-data.yml`: weekly (`0 4 * * 1`, one hour after the Penguin Stats job) plus `workflow_dispatch`, `contents: write` / `pull-requests: write`, `concurrency` with `cancel-in-progress: false`, `timeout-minutes: 60`.
  - Pipeline order: `data:pins` -> `data:fetch` -> `data:stages` -> `data:items` -> `data:recipes` -> `data:constants` -> `data:build` -> `data:handbook` -> `data:ranges` -> `data:recruit` -> `data:skins` -> `data:wiki-banners` (three attempts, 30 s pause) -> `data:banners` -> `data:translate:all` -> `data:validate`.
  - Fails fast when `CRON_PAT` or `GEMINI_API_KEY` is missing; `GEMINI_MODEL` comes from `vars.GEMINI_MODEL`, defaulting to `gemini-3.8-flash`.
  - `data/` growth guard: `du -sb data` before the pipeline and again after `data:validate`; growth above 25% fails before the PR step with the section 14 manual-approval message.
  - The PR is opened by `peter-evans/create-pull-request@v6` with `token: secrets.CRON_PAT` (a PR created with `GITHUB_TOKEN` does not trigger `pull_request` CI), branch `chore/data-update`, `delete-branch: true`, `add-paths: data/ scripts/data/sources.config.ts`, labels `automated` / `data-sync`. The bot never merges it.
- `update-penguin.yml`: switched its automated PR to the same `CRON_PAT` so that CI also runs on Penguin Stats PRs.
- `docs/data-update.md`: documented the new workflow, its schedule, pipeline order, secrets, size guard and review rules.
- Verification: `data:pins --dry-run` reports the already-pinned upstream commit (no config change), 8 new unit tests cover the pin logic, `lint`, `typecheck`, `data:validate` (0 integrity issues), `test` (103 files / 825 tests) and `build` (`NUXT_BUILD_DIR=.nuxt-agent`) all pass; both workflow files parse as YAML and every `run` block passed `bash -n`.
- Deferred: the first live `workflow_dispatch` run after merge, because the data pipeline rewrites `data/` and was not executed locally.

## Gacha: Fix Global Active Banner & Card Proportions (Task 38 / `fix/gacha-active-banner`)

- **Global Active Banner (`PRTS // GLOBAL ACTIVE HEADHUNTING`)**:
  - Fixed an issue where `useGachaPageData(computed(() => settingsStore.dropDataServer))` requested `?server=cn` whenever the user's default drop rates server was set to `cn`, causing `currentEnFullBanner` to be replaced with the CN active standard filler banner (`DOUBLE_77_0_5`).
  - Switched `/gacha` to `useGachaPageData()` (unconditionally Global).
  - In `shared/utils/gachaPageData.ts`, ensured `currentEnFullBanner` and `currentEnBannerId` always resolve to the actual Global EN active banner (`LIMITED_EN_42_0_1`, "Sealed With Time") regardless of server query parameters.
- **Card Proportions on Empty Rate-up (`.gacha-banner--no-rateup`)**:
  - Restricted `.gacha-banner--no-rateup` to `grid-template-columns: minmax(0, 340px)` and `.gacha-banner__art { height: 150px }`, preventing cards without rate-up rosters from stretching across 1440px into a 100px letterbox sliver.
- **Verification**:
  - Added assertion in `tests/e2e/gacha.spec.ts` checking that the active banner displays "Sealed With Time" with rate-up operators visible.
  - Added unit test coverage in `tests/unit/shared/gachaPageData.test.ts` and `tests/unit/server/gacha-page-data.test.ts` verifying `currentEnFullBanner` is preserved across server modes.
  - All 118 test files (979 tests), Playwright E2E, lint, typecheck, data:validate, i18n:check, and build pass cleanly.

## Gacha: Wave 2 Headhunting Permits & Savings Forecast (Task 37 / `feat/wave-2-gacha-calculator`)

- **Headhunting Permits in Depot & Calculator**:
  - Verified and confirmed permit items in `data/items.json`: `7003` (Headhunting Permit, `TKT_GACHA`, 1 pull) and `7004` (Ten-roll Headhunting Permit, `TKT_GACHA_10`, 10 pulls).
  - Extended `useDepotStore`: added computed getters `singlePermits`, `tenRollPermits`, and `totalPermitPulls`.
  - Embedded Single & Ten-roll Permit steppers inside `GachaCalculator.vue`.
  - Linked permits to total rolls calculation (`calculateTotalPulls`) and forecast rolls breakdown (`forecastResult.pullsNow`).
  - Added tactical permits notice in `GachaCalculator.vue` (`.gacha-calc__permits-notice`) showing free pulls breakdown when permits are present.
- **Target Banner Selection & Savings Forecast**:
  - Added `GACHA_INCOME_RATES` in `shared/constants/gameConstants.ts` with sourced documentation:
    - Annihilation: 1,800 Orundum / week
    - Daily Missions: 100 Orundum / day (700 / week)
    - Weekly Missions: 500 Orundum / week
    - F2P total: 3,000 Orundum / week (5 pulls / week)
    - Monthly Card: +200 Orundum / day (+1,400 / week) -> 4,400 Orundum / week (7.33 pulls / week)
    - Conversion: 1 pull = 600 Orundum, 1 Originite Prime = 180 Orundum.
  - Implemented `calculatePullsUntilDate` in `shared/utils/gacha/forecast.ts` calculating available pulls until target banner end date via `days * daily + weekly * (days / 7) + currentResources`.
  - Embedded target banner selector, F2P / Monthly Card toggle, and forecast breakdown directly into `GachaCalculator.vue`.
  - Synced feed selection: clicking upcoming banner cards updates active and forecast target banner.
  - Cleaned up duplicate forecast card component and styles from `app/pages/gacha.vue`.
- **Testing & Verification**:
  - Unit tests passing: `forecast.test.ts` (10 tests), `depot.test.ts` (9 tests), `GachaCalculator.test.ts` (13 tests), `gacha.test.ts` (13 tests).
  - Playwright E2E passing in `tests/e2e/gacha.spec.ts` (4 tests).
  - All project quality checks passing: `npm run lint`, `npm run typecheck`, `npm run data:validate`, `npm run i18n:check`, `npm run test`, and production `build`.

## UX & Inventory: Wave 1 fixes (Task 36 / `fix/wave-1-ux`)

- **Settings Repository Link**:
  - Open source and feedback button links to `https://github.com/Migetsu/ArknightsCalculator` with `target="_blank"` and `rel="noopener noreferrer"`.
  - Added unit test in `tests/unit/pages/settings.test.ts`.
- **Homepage Auth Display & Management**:
  - Displays `displayName` (with fallback to `userEmail` or `Doctor`) when Supabase authenticated.
  - Replaces "Sync account" button with "Manage account" link to `/settings` and hides demo prompt.
  - Added unit tests in `tests/unit/pages/index.test.ts`.
- **Farming Depot Inventory Accounting**:
  - Audit revealed `depotStore.getItemCount(itemId)` returned 0 for currency items (LMD `4001`) because currencies are stored under `currencies.lmd`. Updated `getItemCount` to map `4001` (LMD), `4002` (Orundum), `4003` (Originite Prime).
  - In `app/pages/farming.vue`, updated `have` to use `depotStore.getItemCount(id)` instead of `depot[id] ?? 0`.
  - In `app/stores/farming.ts`, added handling for direct farming mode (`farmingAllowCrafting: false`), subtracting available depot inventory directly from aggregated planner demand.
  - Added unit tests in `tests/unit/stores/farming.test.ts` verifying deficit reductions across both crafting and direct modes.
- **Gacha Pity Tooltip Texts**:
  - Synchronized official mechanic descriptions in `i18n/locales/en.json` (Base rate & soft pity, Limited 300 spark, Standard solo 150 guarantee, Currency conversions).
  - Updated unit tests in `tests/unit/components/gacha/GachaPityTooltip.test.ts`.

## Performance: /gacha SSR payload and LCP optimization (known-issues #48, Task 35)

- **Nitro Gacha Endpoints**:
  - `/api/gacha/banners`: Added `?server=cn|global` query support (defaults to `global`). Serializes a compact projection of active and upcoming banners omitting heavy unneeded fields (`description`, `banner-arts`, raw archive data).
  - Supplies a lightweight `operators` dictionary (`{ id, name, rarity }`) covering only the 67 operators featured in the active and upcoming pools (~2.6 KB JSON vs 218 KB full operators index).
  - Nuxt payload (`__NUXT_DATA__`) on `/gacha` measured at **19.7 KB** (well within the <= 60 KB budget).
  - `/api/gacha/banners/[id]`: Added on-demand banner details endpoint (returns full banner data including descriptions upon selection or click, with client-side caching in `fetchBannerDetail`).
- **Client Route Bundle Optimization**:
  - Removed direct static `data/operators-index.json` (218 KB) imports from `app/pages/gacha.vue` and `app/components/gacha/GachaCalculator.vue`.
  - `operatorsMap` is now derived from the compact `gachaData.operators` payload, preserving 100% compatibility with `GachaBannerCard`, `GachaRateUpOps`, and `GachaCalculator`.
  - Added reactive server switching watching `settingsStore.dropDataServer`.
- **SSR HTML Reduction**:
  - Baseline SSR HTML for `/gacha` recorded at **331 KB** under Slow 4G.
  - New SSR HTML payload measured at **131 KB** in dev and clean ~95 KB body in production with compact banners.
- **Verification**:
  - Full test suite passes: 118 test files, 966 unit tests (including new `tests/unit/server/gacha-page-data.test.ts`).
  - Playwright E2E suite passes (`tests/e2e/gacha.spec.ts`: SSR payload budget, no unneeded descriptions/arts, lifecycle badges verified including 33e.1 upcoming fix, calculator interactivity).
  - Quality gates: `lint`, `typecheck`, `test`, `data:validate`, `i18n:check`, `build` all pass cleanly.

## Performance: /farming & AkItemIcon lazy data delivery (known-issues #46, #47)

- **Nitro Farming Endpoint (`/api/farming/data`)**: Moved heavy farming datasets (`data/penguin/{cn,us}.json`, `data/stages.json`) behind a dedicated server asset route (`server/api/farming/data.get.ts`).
  - Responses are pre-filtered and minified: drop matrices omit `stdDev`, `stagesMap` is limited to relevant candidate stages with game data flags, and `itemsMap` contains compact metadata (`id`, `name`, `rarity`, `iconId`).
  - In-memory process caching with `Cache-Control: public, max-age=3600`.
  - `/farming` page chunk size decreased from **1,370 KB** down to **27 KB** (over **98% reduction** in client JavaScript).
- **AkItemIcon On-Demand Item Lookup (`/api/items/[id]`)**: Removed static `data/items.json` (316 KB) from `AkItemIcon.vue` and `FarmingDeficitTable.vue`.
  - Added `/api/items/[id]` endpoint backed by Nitro server asset `items.json` and in-memory Map cache.
  - Implemented `useItemMeta` composable with client-side Map cache, request de-duplication, SSR prefetch (`useRequestFetch`), and fallback to initials/placeholder.
  - Zero network overhead when props (`tier`, `name`, `iconId`) are provided directly by caller components.
- **Verification**:
  - Full test suite passes: 117 test files, 957 tests (including new `farming-data.test.ts` and `item-data.test.ts`).
  - E2E tests (`farming.spec.ts`, `depot.spec.ts`) pass against port 3001.
  - `lint`, `typecheck`, `data:validate`, `i18n:check`, and `build` pass with zero warnings/errors.

## In progress

- Machine translation of CN-only content via Gemini API — complete.
  **No `[Pending Translation]` remains** in `data/operators/` or `data/constants.json`.
  Coverage includes terminology tooltips and operator role tags.
  Runbook and rationale: `docs/i18n-machine-translation.md`.

## Next

- Translation scheduling is covered by `update-data.yml` (Task 30), which runs
  `data:translate:all` after the data refresh and opens a single PR; a separate
  `update-translations.yml` is not needed.
- Module `PLN-02`: Operator planner store & target state persistence via Pinia.
- Module `DEP-01`: Depot inventory management & craft tree decomposition core.

## Known issues

- Tracked in `docs/known-issues.md`.

- **Task 63 — Limited Banner Priority, Lifecycle & Per-Banner Pull Counters (`fix/limited-banner-lifecycle-and-pulls`):**
  - **Reported (2026-11-17):** the site kept a regular Joint Operation pool as the current banner although the event pool "Hunters of the Umbral Wilds" was live; the SPARK card stayed at `0 / 300` after 10 pulls on that event banner.
  - **Root causes:** (1) `getBannerLifecycleStatus` used the CN `endTime` for a banner with confirmed Global dates, so a live Global release was classified as `ended`; (2) the dataset predated the EN pool record (synced later by PR #151); (3) SPARK only read `LMTGS_COIN_*` depot items, and LINKAGE/collab pools have no spark coin — their pull counter arrives in the Yostar `gacha.limit` payload.
  - **Fixes:**
    - Lifecycle now delegates to `getEffectiveGlobalWindow` for confirmed Global dates, so a paired CN banner is `active` while its Global window is open.
    - Selected banner priority stays limited-first (`LIMITED`/`LINKAGE`/`type: limited`), which now resolves to the EN `LINKAGE_EN_42_0_5` record from the refreshed dataset.
    - New `bannerPulls` field in the Yostar sync payload (mapper captures every `gacha.limit`/`gacha.lmtgs` counter, not only pools with a coin); the sync modal stores it in `arkcalc_banner_pulls` on the device.
    - Dashboard SPARK reads `bannerPulls[banner.id]` (or the paired pool) first, then falls back to the spark coin. Goal is 300 for spark banners and 120 for LINKAGE guarantees; regular pools no longer contribute a meaningless zero.
  - **Tests:** lifecycle regression for confirmed windows, mapper `bannerPulls` cases, storage normalization/compartments, dashboard collab case `10 / 120`; `vitest` 124 files / 1 034 tests, E2E green.

- **Task 64 — Self-Updating Data Pipeline & Pity-Based Pull Counters (`fix/self-updating-data`):**
  - **Reported:** the pull counter did not change after a Yostar sync, and every game update needed an agent to refresh dataset pins before the daily cron could merge.
  - **Pull counter root cause:** collab (LINKAGE) pools report their counter under `gacha.normal[poolId].cnt`, not under `gacha.limit`; the mapper only read `limit`/`lmtgs`, so `bannerPulls` stayed empty.
  - **Fixes:**
    - Mapper reads `gacha.normal` as well (max across sections), so LINKAGE pools without a spark coin still expose their counter.
    - Dataset integrity tests are now invariant-based instead of pinning exact totals: art/rate-up/provenance sums must equal the committed dataset size, ranges/operators/stages/skins only need sane lower bounds. A data sync no longer turns `main` red, so the daily workflow can merge itself.
    - `update-data.yml` runs twice a day (04:00 and 16:00 UTC), refreshes `data/asset-manifest.json` from the public asset tree before building banners, and still merges only after green CI.
  - **Tests:** mapper `gacha.normal` case, resilient dataset invariants; full `vitest` suite green.
  - **Docs:** `docs/known-issues.md` records that the displayed counter is the pool pity counter (resets after a 6★) and is device-local.

- **Task 65 — Featured-Only Banner Catalogue (`fix/featured-banners-only`):**
  - **Requested:** show only limited and event banners; hide standard, joint-operation (DOUBLE/CLASSIC_DOUBLE) and kernel (CLASSIC/FESCLASSIC) pools.
  - **Fix:** new shared `isFeaturedBanner()` allow-list (`LIMITED`, `LINKAGE`, `SPECIAL`). It now drives the current-banner selection (`buildGachaPageData`), the upcoming CN window (`getUpcomingBanners`), the dashboard "next banner" widget and the `/gacha` list. The page filters became **All / Limited / Event**; the unused standard/joint-operation filters were removed.
  - **Tests:** featured filter unit cases, updated upcoming fixtures, page filter assertions and the dynamic `EXPECTED_UPCOMING` oracle; the stored-session tests were de-timed (their hardcoded expiry had passed, which was unrelated but blocking).
  - **Behaviour note:** when no limited/event pool is active the hero section shows its empty state instead of falling back to a regular pool. Spark tracking follows the same featured banner.

- **Task 66 — Standard Banners Listed, Premium Priority (`feat/standard-banners-and-asset-automation`):**
  - **Requested:** show Standard Headhunting banners again, but keep a live limited/event pool as the current banner.
  - **Fix:** the allow-list is now `PREMIUM` (`LIMITED`, `LINKAGE`, `SPECIAL`) plus `STANDARD` (`NORMAL`, `SINGLE`); kernel (`CLASSIC`/`FESCLASSIC`) and joint-operation (`DOUBLE`/`CLASSIC_DOUBLE`) pools stay hidden. `buildGachaPageData` picks a live premium pool first, then the dataset's current banner, then the newest standard pool; CN mode mirrors the same priority. `/gacha` filters are **All / Limited / Event / Standard**.
  - **Tests:** priority unit cases (premium wins over a live standard pool, standard is the fallback), updated upcoming fixtures and filter counts.

- **Task 67 — Automated Asset Publication (`feat/standard-banners-and-asset-automation`):**
  - Owner added the `ASSETS_REPO_TOKEN` secret (fine-grained PAT with write access to `Migetsu/arkcalc-assets`).
  - New `.github/workflows/update-assets.yml` runs weekly (Monday 06:00 UTC) and on demand: generates operator thumbs/hero art (cached between runs), banner thumbnails into a shallow clone of the assets repository, pushes them, then bumps `OPTIMIZED_ASSETS_COMMIT` and `data/banner-arts.json` on a branch, opens a PR and merges it only after green CI. If the secret is absent it exits with a notice instead of failing.
  - Manual steps from `docs/assets.md` §6.1 are now only needed for a token rotation or a forced rebuild.

- **Task 68 — Asset Automation Verified (`fix/assets-token-scope` / run 44920767003):**
  - The owner re-issued `ASSETS_REPO_TOKEN` for the correct repository (fine-grained, Contents: Read and write) and stored it as a repository variable.
  - Workflow accepts `secrets.ASSETS_REPO_TOKEN || vars.ASSETS_REPO_TOKEN`; a preflight `git push --dry-run` proves write access before generating anything, and the copy step publishes only missing files (the existing 434 thumbs are never re-encoded).
  - First successful run generated thumbs/heroes for all 440 operators, generated banner thumbnails, cloned the assets repository, passed the write preflight and exited with **No asset changes to publish** — the published set is already current, so no pin bump was needed. The pin path (push → bump `OPTIMIZED_ASSETS_COMMIT` → PR → wait CI → merge) activates automatically on the next new artwork.
  - Schedule: Mondays 06:00 UTC plus manual dispatch; `public/art` is cached by `operators-index.json` so weekly runs only process new operators.

- **Task 69 — Wiki Banner-Art Fallback & Auto-Bumped Upstream Pins (`feat/wiki-banner-art-fallback`):**
  - **Reported:** new banners (e.g. "Cinders of Snow", "Joint Operation 4") rendered the placeholder, and new CN operators (Talulah, Olga) had no avatar/art.
  - **Root causes:** the banner generator only read the `fexli/ArknightsResource` mirror, which lags days behind a release; the operator-art pin (`ASSET_REPO_COMMIT`) pointed at a snapshot from 2026-10-09, before those operators existed in the upstream mirror.
  - **Fixes:**
    - `build-banner-thumbs` now fetches the rendered wiki page `Headhunting/Banners/Upcoming?action=render`, parses every banner card (title, 1024px image, CN window) and uses it as a secondary source when fexli has no art. Mapping is by CN start date with a normalized-name fallback (`mapBannersToWikiCards`, unit-tested).
    - New `data:bump-pins` script refreshes `ASSET_REPO_COMMIT` and `FEXLI_REPO_COMMIT` to the latest upstream commits before generation; `build-banner-thumbs` reads the fexli pin from `resolveAsset` instead of its own constant.
    - `update-assets.yml` runs after every successful "Update Game Data" run (plus weekly and manual), refreshes pins and the asset manifest, generates thumbs/banner art, rebuilds `data/banners.json` so `hasArt` reflects wiki fallback art, and commits `data/` together with the pin bump.
  - **Verified live:** the wiki parser found 12 cards; against the committed dataset it resolved exactly the three missing CN banner arts (`LIMITED_79_0_1` Cinders of Snow, `NORM_79_0_3` Stronghold Headhunting, `NORM_79_0_4` Joint Operation 4); the wiki PNG converts to a 480px WebP (26 KB).
  - **Tests:** `vitest` 128 files / 1 047 tests, `eslint`, `typecheck` green.

- **Task 70 — Asset Pipeline End-to-End Verified (`fix/pin-assets-head-and-manifest-cache`):**
  - Publication chain completed: `Migetsu/arkcalc-assets@23ff68a` now holds Cinders of Snow (`LIMITED_79_0_1`), Stronghold Headhunting (`NORM_79_0_3`) and Joint Operation 4 (`NORM_79_0_4`) art plus thumbs/heroes for the new operators (Talulah, Dominion).
  - `OPTIMIZED_ASSETS_COMMIT` now always tracks the assets repository HEAD (a run that published in a previous attempt no longer leaves the site on an older pin).
  - `build-asset-manifest` caches Git trees per commit SHA and retries GitHub 5xx responses; the rebuilt manifest reports **Art 440/440, Items 859/859, missingAvatarIds: []**.
  - Production verification (`6fbf55f`): every upcoming banner image loads (`Cinders of Snow`, `Joint Operation 4`, `orient #8`, `Drifter of the Depth` included) and `char_4247_oxi` / `char_4246_dminon` detail pages load hero + portrait art; `/operators` shows zero broken images.
  - Automated path: data sync → `workflow_run` triggers `Update Optimized Assets` → pins + manifest refreshed → wiki/fexli art generated → assets pushed → PR with pins and flags → merged after green CI.

- **Task 71 — Depot Stock Now Covers Crafting Ingredients (`fix/farming-depot-ingredients`):**
  - **Reported:** the farming page demanded ~69 Semi-Synthetic Solvent (`31043`) while the depot held 92; the stage card listed it as a contribution even though the item was covered.
  - **Root cause:** `activeDeficit` subtracted depot stock only from the planner's goal materials. Solvent is consumed indirectly by crafting T4 materials (`31044`, `31064`), so the optimizer expanded that demand inside the recipe tree and never saw the 92 in stock. Result: 81 solvent of "required" output and a misleading badge in the 12-10 stage card.
  - **Fix:**
    - `optimizeFarming` accepts `stock`; the crafting evaluation starts with drops **plus stock**, so stocked ingredients satisfy demand without farming, and stage contributions only list items whose net requirement is still positive.
    - The store now passes **gross** planner demand plus a stock map (LMD and EXP cards excluded because those deficits are already netted separately), so stock applies to every item in the recipe tree, not only the final ones.
    - The breakdown table shows gross need with net "to farm" and hides rows whose remaining quantity is zero.
  - **Verified:** reconstructed the reported plan (Eyjafjalla Hvít Aska E2 L90, Angelina the Mellow Wish E2 L60, Thumpy E2 L60 + masteries): without stock the optimizer lists 81 solvent contributions; with `stock: {31043: 92}` the solvent contributions disappear and total sanity drops by ~460 AP.
  - **Tests:** optimizer stock cases (fully covered, partially covered, stocked crafting ingredient), updated store semantics; `vitest` 129 files / 1 054 tests, `eslint`, `typecheck` green.

- **Task 72 — Explainable Material Breakdown (`fix/farming-breakdown-clarity`):**
  - **Reported:** the plan asked to farm 10 Refined Solvent although the depot could craft 32, and the stage card's `x10` looked like the total requirement; the page did not explain why 12-10 was chosen over the per-item best 9-4.
  - **Root cause (UI):** the table only showed Need/Have/To farm for _demand_ items and the stage badge showed expected drops; neither exposed how much of an item was covered by workshop crafting, so "10 to farm" was indistinguishable from "10 needed in total". Stage selection is a joint LP optimum across all missing items, so a single item's cheapest stage can differ.
  - **Fix:**
    - `optimizeFarming` now reports `itemDetails` per demand item: `required`, `fromStock`, `crafted`, `farmed`, `missing`; stock is consumed before stage drops so coverage is attributed correctly.
    - Breakdown table gained a **Craft** column and now renders `Need / Have / Craft / To farm` (e.g. `42 / 0 / 32 / 10`), hiding rows with zero gross need.
    - Stage badges are sorted by remaining need (not drop rate), tooltips show the remaining need, and a hint explains that stages are chosen jointly to minimise total sanity.
  - **Verified:** optimizer tests assert the item breakdown for partial stock (100 demand / 40 stock → fromStock 40, farmed ≥60) and for a stocked crafting ingredient (31044 crafted 1, missing 0); production seeded check shows `Craft` values in the table. `vitest` 129 files / 1 054 tests, `eslint`, `typecheck`, `i18n:check` (795 keys) green.

- **Task 73 — Farming Breakdown Reports Total Requirement (`fix/farming-breakdown-numbers`):**
  - **Reported after #176:** the new columns showed implausible numbers (e.g. “Craft 16” for a goal demand of 4, “To farm 79 037” for Sugar), making the plan look broken.
  - **Root cause:** `itemDetails.required` used the goal demand only, while `crafted`/`farmed` count **all** occurrences, including intermediates consumed by other crafts, and the evaluation could process the same item twice when it appeared more than once in the crafting order.
  - **Fix:**
    - `evaluateCrafting` consumes each item's pending amount exactly once.
    - `itemDetails.required` is now the **total requirement** (goal demand plus consumption by crafts), so `required ≈ fromStock + crafted + farmed + missing` and every column reconciles (e.g. solvent `24 = 4 stock + 20 farmed`, Refined Solvent `16 = 13 crafted + 3.7 farmed`).
    - Expected drops are rounded to one decimal in the table.
  - **Verified:** seeded production run with a partial stock shows coherent rows; tests cover partial stock, fully covered demand, and a stocked crafting ingredient.

- **Task 74 — Breakdown and Stage Badges Now Agree (`fix/farming-stock-covered-demand`):**
  - **Reported:** Refined Solvent showed `Need 8 / To farm 0` in the breakdown while stage 12-10 still listed `x10` Refined Solvent.
  - **Root cause:** an item fully covered by depot stock was removed from the demand **before** optimization (`coverableDemand`), but it can still be consumed by other crafts (Refined Solvent is used by Nucleic Crystal Sinter, `31044 ×2` per craft). The breakdown then fell back to the goal quantity (`8`), while the optimizer's total requirement (`52`) produced the stage badge (`~10` after stock and crafts).
  - **Fix:** stock-covered items stay in the demand; stock is applied only inside `evaluateCrafting`, so `itemDetails.required` is the true total and every surface uses the same numbers. Regression test covers `{31044: 8, 30155: 6}` with 11 refined in stock.
  - **Reconciliation:** `Need ≈ Have + Craft + To farm`; Refined Solvent now reads `52 / 11 / 32 / ~9.9`, matching the `x10` stage badge (rounded expected drops).

- **Task 75 — Whole Units in “To farm” (`fix/farming-whole-units`):**
  - **Reported:** `To farm` showed fractional values (2.1, 1.9), which cannot be farmed.
  - **Root cause:** the column displayed `farmed` (expected drop yield, fractional by nature) instead of the whole requirement left after stock and crafts.
  - **Fix:** `itemDetails.remaining = ceil(required − fromStock − crafted)` is an integer and is what the table renders; stage badges show expected drops as an estimate with a `~` prefix and a rounded whole number. Items fully covered show `To farm 0`.
  - **Tests:** integer `remaining` assertions for partial stock (60) and stock-covered ingredients; table tests use whole values.

- **Task 76 — Materials Panel Redesign (`feat/farming-materials-panel`):**
  - **Requested:** replace the opaque `Material breakdown` table with a clear list of required materials, what still needs farming, and which resources feed which crafts.
  - **New panel (`FarmingMaterialList`):**
    - Summary chips: how many materials still need farming and how many are covered.
    - **To farm** section: one row per material with integer `to farm`, plus `need / have / craft` and, for each row, `Recipe:` (what it is crafted from) and `Used to craft:` (which higher-tier items consume it).
    - **Covered by stock & crafts** section with the same detail, collapsed below.
    - Explicit empty state when nothing needs farming.
  - **Data:** `itemDetails` now also includes crafted ingredients (not only direct planner goals), so dependencies such as _Refined Solvent → Nucleic Crystal Sinter_ are visible even when the solvent itself is covered by stock. Recipe chains are derived from `data/recipes.json` and the planned craft counts.
  - **Tests:** component tests for sections, usage/recipe lines and the empty state; page/farming tests updated; `vitest` 129 files / 1 055 tests, `eslint`, `typecheck`, `i18n:check` (807 keys) green.

- **Task 77 — Dedicated Stages per Material + Prologue Fallback (`fix/farming-dedicated-stages`):**
  - **Reported:** the plan farmed Sugar Substitute on 1-7 (`~x16`, 5.9%/run) even though 0-7 guarantees it; low-rate byproducts from stages chosen for other items were treated as a valid source.
  - **Root causes:** (1) the US Penguin snapshot does not track prologue stages, so 0-7 was absent and the optimizer used the 1-7 byproduct; (2) the LP let any drop rate satisfy demand, so a 5.9% byproduct competed with a dedicated stage.
  - **Fixes:**
    - `readFarmingData('global')` merges permanent prologue stages (`0-1…0-11`) missing from the US snapshot from CN (`mergeMissingPrologueStages`, tested).
    - New `preferDedicatedStages` option: each item is covered only by its cheapest stage (sanity per expected unit); other stages' drops are no longer constraints. The farming store enables it.
    - Stage hint updated: each material is farmed on its cheapest dedicated stage; other drops are extra.
  - **Verified on the account data:** Sugar Substitute now comes from **0-7 ×4** (guaranteed) instead of 1-7; plan sanity dropped from 26 226 to **15 621** with the same zero missing items, because low-rate byproduct constraints no longer inflate the run counts.
  - **Tests:** dedicated-vs-joint fixture, prologue merge assertion, full suite 129 files / 1 057 tests, `eslint`, `typecheck`, `i18n:check`.

- **Task 78 — Farming Defaults to Global Drop Data (`fix/farming-default-global-data`):**
  - **Found during the dedicated-stage verification:** the settings default for `dropDataServer` was `cn`, and the server-side render has no localStorage, so the first paint of `/farming` always used CN drop data. Plans therefore included CN-only event stages (GT-4, OS-7, 17-5, MN-4) that do not exist on Global, and the prologue/0-7 merge was bypassed until the user toggled the server manually.
  - **Fix:** default (and reset) is now **global**; the farming API cache dropped from 1 hour to 5 minutes so a new deploy's stage data reaches clients promptly. Explicit CN selection still works and is persisted per device.
  - **Verification:** with the captured account state and no stored override the page now plans against the Global snapshot, uses 0-7 for Sugar Substitute and contains no CN-only event stages.

- **Task 79 — Stale Penguin Drop Patterns Filtered (`fix/penguin-current-drop-list`, `fix/farming-dedicated-stages` follow-up):**
  - **Reported:** the plan farmed Compound Cutting Fluid on 14-11, but the current in-game stage no longer drops it.
  - **Root cause:** Penguin's matrix keeps rows from **ended drop patterns** forever. For `main_14-10` (code 14-11) the Compound Cutting Fluid row ended in 2024, while the stage's current pattern drops Device/Sugar/etc. The pipeline aggregated both, so a 70.8% stale rate survived.
  - **Fix:** `fetch-penguin` now filters matrix rows against the stage's **current `dropInfos`** published by Penguin's stages API; items no longer in the stage's drop list are discarded. Prologue merge and dedicated-stage selection stay in place.
  - **Verified:** regenerated `data/penguin/{us,cn,benchmark}.json` (US 188 active stages); 14-11 no longer has 31053, and the account plan farms Compound Cutting Fluid on **12-17** (45.1%/run, 36 to farm) instead. Total plan sanity 16 188; Sugar Substitute still on 0-7.
  - **Tests:** farming-data/optimizer suites updated for the regenerated snapshot; full suite 129 files / 1 057 tests, `eslint`, `typecheck`, `i18n:check` green.

- **Task 80 — Only Currently Farmable Stages (`fix/farming-farmable-stages`):**
  - **Reported:** Loxic Kohl planned on GT-5 (44.5%/run, 15 AP) instead of 14-18 (74.5%/run, 24 AP) from Penguin.
  - **Root causes:** (1) archived event stages (`a001_05_perm` → GT-5, `act*_perm` → DM-7/WD-8, side-story `S2-6`) still carry drop rows and were treated as farmable; (2) `tough_*` (Adverse) stages were discarded when a `main_*` variant existed, so 14-18's 74.5% row was replaced by the 65% standard one; (3) the 300-sample threshold hid 14-18 entirely (146/149 samples).
  - **Fixes:**
    - Candidate stages are limited to numbered main-story stages, `DAILY` supply stages and events whose close time is still in the future; archived events and `S*` side stories are excluded.
    - `tough_*` stages are no longer dropped, so Adverse rates can win.
    - `DEFAULT_MIN_SAMPLE_SIZE` lowered to 100 (14-18 standard/tough included; 0-7 and other stable stages unaffected).
  - **Verified on the account:** Loxic Kohl → **14-18 (Adverse) ×19, 74.5%/run**; Sugar Substitute → **0-7 ×9**; Compound Cutting Fluid → **14-15 ×71**; no GT-5/DM-7/WD-8/S2-6. Plan sanity 16 069; every `To farm` integer and reconciled.
  - **Tests:** optimizer fixture updated to a main-story code; full suite 129 files / 1 057 tests, `typecheck` green. Data growth 0.55% of `data/`.
