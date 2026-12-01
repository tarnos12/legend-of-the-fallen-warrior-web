# Claude working notes — Legend of the Fallen Warrior

Gotchas, design decisions and history that earlier Claude sessions kept in one
PC's private memory, moved here (2026-12-01) so every session — local, other
PC, or cloud — can read them. **Written July 2026; verify against the code
before relying on a detail.** Code map: `ARCHITECTURE.md`; state + roadmap:
`HANDOFF.md`.


---

## canvas-combat

_Canvas wave combat is THE combat system (2026-07); design decisions, battle.js API, verification gotchas_

User request (2026-07): replace click-combat with canvas combat — selecting an enemy spawns
1-5 copies that run in and bounce-attack; hero auto-attacks by weapon+range; spells auto-cast.
Prototyped visual-only first, then promoted to real gameplay (commits 0e76e9e, e1088f4).

**Architecture:** `ui/battleCanvas.js` intercepts `window.startBattle` (Fight button) and runs
the wave on `#battleCanvas` (index.html, above monster panel). ALL combat rules live in
`systems/battle.js` as an exported API (single source of truth, classic 1v1 button combat kept
intact but unreachable): `heroStrikeRoll`/`heroSpellRoll`, `monsterAttack(monster, target)`
(target = clone hp pool for thorn/counter), `grantKillRewards`, `displayLogInfo`.

**Balance decisions (deliberate, to preserve old 1v1 balance):**
1. Wave attacks ROUND-ROBIN at the old one-attack-per-turn rate (~1s) — naive per-enemy
   attacking gave up to 5x incoming dps and killed fresh chars (verified live).
2. Per-kill reward + FULL-HEAL cadence (grantKillRewards + displayLogInfo per enemy death) —
   a 5-wave = 5 sequential old battles. Without per-kill heals, 3+ waves were lethal.
3. Defeat = real playerDead (gold/exp loss, 5s revive); startWave guards `isDead`.

**Gotchas (cost real debugging time):**
- rAF is SUSPENDED in hidden tabs → sim loop is setTimeout(16ms) with fixed 50ms substeps
  over real elapsed time (capped 1.5s) — real-time speed even under background clamping.
  (Same lesson as fadeLog; third time this bit us.)
- Mid-session Vite HMR on battleCanvas.js orphans the running wave/module instance →
  "frozen" waves during dev. NOT a product bug — always full-reload the tab after editing
  the module before judging behavior.
- preview_eval has a 30s cap — poll waves with multiple short evals, not one long await.
- Dev-only `window.__battleCanvasDebug` (getWave/startWave/...) exists for exactly this.
- The preview-tool screenshot pipeline is unreliable in this env; the autoplaying looping
  `#myAudio` blocks captures too (one clean shot obtained after removing it). Verify canvas
  via getImageData sampling + `__battleCanvasDebug` state instead.

**Weapon behavior matrix (2026-07, commit 617226f):** `systems/weaponBehavior.js` →
`weaponCombatProfile(weapon?)` = class base + item special-stat modifiers. Classes: sword
fast+crit+parry / axe cleave(3, 0.6 falloff) / mace slow+1.8x+25% stun (stunned enemies skip
their round-robin turn) / staff splash / bow pierce(3, 0.5 falloff). Special stats (the
future-affix hook, tooltip-whitelisted): 'Attack speed' %, 'Extra targets' +n, 'Stun chance' %.
Profile re-resolved per sim tick → mid-wave weapon swap works. Secondary cleave/pierce/splash
dmg derives from primary roll (NO lifesteal/mastery per extra target). battle.js rolls take
mods: heroStrikeRoll {damageMult, critBonus}, monsterAttack {parryBonus}. Item affix
GENERATION not built yet — itemDrop would roll these stats onto weapons later.

**Idle loop (2026-07, commit 127f434):** combat runs CONTINUOUSLY — permanent step loop
(HMR-safe via window.__battleCanvasLoop guard) auto-starts the selected wave 1.2s after each
end and after the 5s revive. `#battleControls` bar: area select (unlocked only), wave ◀ x/N ▶
(clamped to quest-unlocked/isShown monsters — waves ARE the area's monsters in id order),
"Auto progress" checkbox (default on): clear → advance if next isShown; death → step back one
wave. Selection persists on player.properties.combatArea/combatWave/combatAutoProgress (old
saves backfill via load()'s missing-property pass — NO gameVersion bump needed for new
properties). Monster HP HALVED (level*75, was *150) for pacing — snapshot regen was required
(derived-stats + CreateMonsterHtml). Old Fight buttons = manual wave selection.

**Idle-game feature batch (2026-07, commits cdd44e6..a437aaa):**
- Progression visibility: `data/waveUnlocks.js` = quest.js thresholds as a display table
  (pattern: 10 kills of prev monster, or 1 for boss tiers ids≡7,0 mod 8); combat-sim test
  asserts table↔quest() consistency. Control bar shows "🔒 next: x/y kills"; monsterUI.js is
  now the area PROGRESSION panel (old Fight-button panel gone; changeMonsterPage deleted;
  changedTabmonster = area-select-by-index for rebirth). Warp button lives in the control bar.
- Loot affixes: itemDrop rolls ONE behavior affix on Rare(20%)/Epic(35%)/Legendary(50%)
  weapons: Attack speed / Stun chance 5-10% (Leg 10-20%), Extra targets +1. Rarity weights:
  Legendary 0.2%, Epic 0.8%, Rare 3% — tests use craftItemQuality 'Master' (forces Rare+
  deterministically) / 'Common'.
- combat-sim tests: stub HTMLCanvasElement.getContext with a no-op Proxy BEFORE importing
  battleCanvas, drive via debug pump(). GOTCHA: updateHtml() needs the #Strength/#totalX spans
  that primaryStatUpdate/secondaryStatUpdate create — call them in test setup (newGame/load do
  it in production).
- Offline progress: `systems/offline.js`; saves stamp savedAt; load() → applyOfflineProgress
  (after versionCheck): kills of the saved wave at estimated rate (avgDmg/cooldown×hit×1.2 /
  maxHp ×0.7), caps 8h/300 kills/60s min, real grantKillRewards per kill in QUIET mode
  (quiet param threaded grantKillRewards→monsterExperience→monsterGold→monsterItemDrop skips
  per-kill DOM; render once after — 300 kills ≈180ms, was 7s+). Banner #offlineSummary.
  Fixed pre-existing inventory off-by-one (drop cap check was <=).

**5-wave rework + map/bestiary/shiny (2026-07, commit 19c37fa):** `data/waves.js` groups each
area's 8-monster chain into 5 waves (solo opener / 3 middle pools of 2 / solo boss duel);
spawns pick semi-randomly among a wave's UNLOCKED members (quest chain untouched — unlocks
join the pool). Enemies are per-enemy {monster, img, shiny}; wave.monster is GONE (wave.pool).
startWave(key) pins the pool to that monster (tests/farming). ~5% spawns are SHINY: x3
exp/gold, x2 drop roll (threaded via grantKillRewards(m, quiet, shiny)). `travelTo(areaType)`
exported for `ui/mapUI.js` (canvas node map, #tab_mainMap) — placeholder biome nodes until
real map art. `ui/bestiaryUI.js` (#tab_mainBestiary) derives everything from killCount tiers
(1/10/25/100 = name/stats/rewards/mastered) — NO new save fields. Old saves' combatWave
clamps into 0..4. Drop tables per monster = future work (bestiary + map placeholders exist).

**More verification gotchas:** hidden preview tabs hit Chrome INTENSIVE throttling (~1 timer/
min) — sim crawls between evals; use `__battleCanvasDebug.pump(seconds)` (synchronous update()
loop) for deterministic combat tests, and `giveWeapon(subType, {stats})` to test classes.
preview_eval hard cap ~30s — keep awaits short.

**Sprite preloading (3b8841b, 3782b78):** battleCanvas preloads all 64 monster+race sprites at
first idle tick; idleTick HOLDS the wave until the wave monster's + hero's img.complete (8s
cap; complete is true on error too so missing files can't stall). idleTimer resets while
non-fightable (start screen/dead/no monsters) so the cap measures actual sprite wait.

**jQuery-null-forgiveness regressions (THIRD instance — check this class whenever a fresh-page
path breaks):** original `$('#shopOther')` no-op'd when the pane didn't exist (fresh page →
Load runs shopOther() before createShopTabs() ever built the panes); the template conversion's
`getElementById().innerHTML` THREW and killed load() midway (potions/professions/crafting/
autoSave/versionCheck never ran). Byte-identical golden masters do NOT catch this — the test
fixture had the pane. Guard restored (shopUI.js). Same class previously: battle.js
#monsterImage, fadeLog.

Removed along the way: Google Analytics, Ko-fi overlay, Chatango embed (external scripts).
`startingScreen()` still hard-crashes if `#myAudio` missing (known fragility).

---

## refactor-gotchas

_Landmines to avoid when refactoring LoFW so saves/gameplay don't break_

Things that can silently break the game when refactoring LoFW. See [modernization](#modernization).

- **Saves are `btoa(JSON.stringify(...))` in localStorage**, 4 slots (`EncodedSave`, `EncodedSave1..3`) + import/export. Renaming any `player.properties` key or global breaks old saves; `load()` only backfills missing keys from `defaultValues`.
- **State is ~260 global functions + globals** (`player`, `playerInventory`, `equippedItems`, `monsterList`, `logData`, ...) shared across files via `<script>` global scope. Moving code into modules/IIFEs will break inline `onclick=` handlers in the HTML unless those functions stay global (or are re-exposed on `window`).
- **js/itemList.js is 100% dead** — the whole 4238-line file is inside one `/* ... */` block comment; no live refs. Real items are generated procedurally in js/itemDrop.js (`getItemType` + `itemTypes`). Its script tag was removed in Phase 1; file kept as data reference.
- **jQuery UI is loaded from the https CDN** (not vendored) — `.draggable/.resizable/.dialog` need it; it must load AFTER local jQuery 1.11.3. Game won't run fully offline until P3 vendors it.
- battle.js + itemList.js were the only files missing `"use strict"`; battle.js got it in P1 (after fixing a leaked `regen` global).

---

## tooling-and-tests

_Vitest/ESLint/Prettier setup for LoFW, how to run it, and gotchas_

Dev tooling added 2026-06-29 (see [modernization](#modernization)). Node is at `C:\Program Files\nodejs\` — Claude Code inherits a stale PATH, so prefix Bash calls with `export PATH="/c/Program Files/nodejs:$PATH"` (or call `node`/`npx` via full path). Commands:
- `npm test` → `vitest run` (once). `npm run test:watch` for watch. Tests live in `test/**/*.test.js`.
- `npm run lint` → `eslint src test`. `npm run format` / `format:check` → Prettier.
- `npm run build` / `dev` / `preview` (Vite) as before.

**Vitest (jsdom):** config is in `vite.config.mjs` under the `test` key (environment: jsdom, globals, include test/**). jsdom is REQUIRED because importing the game modules touches `document`/`window` at import time (Object.assign(window,...), document.addEventListener). 34 tests / 6 files (2026-07): `smoke` (graph imports cleanly; anchored by save.js + gameControls.js since core.js no longer pulls the graph), `logic`, `game-data` (the SAVE-WIPE GUARD: `player.properties.gameVersion === currentGameVersion`), `render` (byte-exact snapshots of all 13 deterministic renderers + fixed-item tooltips — the golden-master technique made permanent; regenerate DELIBERATELY with `vitest run -u` after reviewing the diff; in-file test order is part of the fixture because checkHeroRace→raceStats mutates player), `derived-stats` (known-good-number snapshots of player.functions + monster001/005 stats), `save-roundtrip` (real saveGameFunction/load round trip against the real index.html body). **test/utils.js** shared helpers: `stubJQuery()` (chainable Proxy stub), `loadGameDom()` (loads the REAL index.html body + recreates the dynamically-created #shop* panes), `captureRender(fn, id)` (raw innerHTML setter-spy capture). Writing tests: import from the module that EXPORTS the symbol; onclick handlers are window-only — call via `window.X` after importing their module. Some funcs call Log() → #logConsole must exist. getItemType's 5th arg does NOT force rarity (it's rolled) — assert invariants, not exact rarity. Use `vi.useFakeTimers()` when touching save/load (autoSave + interval loops).

**ESLint (flat config, `eslint.config.js`):** `no-undef` AND `no-unused-vars` are ERRORS (all 26 legacy dead locals were cleaned 2026-07 — incl. dead craftCost/craftItemTypes/materiaType data blocks and getNum/getItemValue/resetIsEquipped; only non-pure initializers kept were save.js's two setInterval calls). Lint must be COMPLETELY clean (0 errors, 0 warnings). Still relaxed: no-redeclare, no-prototype-builtins, no-useless-escape, eqeqeq. Globals: browser + `$`/`jQuery`. The unused-vars pass also caught a REAL bug: changedTabInventory had dropped off window during the ESM conversion → inventory tab clicks threw (fixed: registered in inventoryUI.js's window block).

**Prettier:** `.prettierrc.json` (tabWidth 4 to match the game files, singleQuote, printWidth 100, semi, es5 commas), `.prettierignore` (dist, node_modules, public/ vendored, package-lock). All of src/ + test/ was bulk-reformatted once (AST-safe; build+tests+lint+live-playthrough verified after). That reformat commit is in `.git-blame-ignore-revs` — activate with `git config blame.ignoreRevsFile .git-blame-ignore-revs`.

**Dead code removed** (ESLint-guided, each verified 0-ref): craftingHtml2 (also had a pre-existing undeclared `itemSubTypeTab` + never-defined `changeItemSubType` bug), 10 vestigial core scratch vars, 10 dead functions (mainLog/drawLog/isDeadLog/masteryLog/dropLog/showNumber/changeGameStyling/changeTabWeapon/itemTooltipTest2/removePotionBuff), and orphaned unused imports. NOTE these are GONE now — don't cite them as existing.

---

## deployment

_Live at tarnos12.github.io/legend-of-the-fallen-warrior-web; npm run deploy (gh-pages branch); gh token has workflow scope since 2026-12-01_

Deployed 2026-07-04 (user-approved GitHub Pages publish):
- **Live game:** https://tarnos12.github.io/legend-of-the-fallen-warrior-web/
- **Source repo (public):** github.com/tarnos12/legend-of-the-fallen-warrior-web
- **Redeploy:** `npm run deploy` (scripts/deploy-pages.mjs: vite build → force-push dist/ +
  .nojekyll as the gh-pages branch). NOT automatic on push — run it after meaningful changes.
- Builds use `base: './'` (vite.config, build-only) so the bundle works from the Pages
  subpath; Vite rewrites index.html's absolute public-asset URLs. Dev server keeps '/'.

**Why:** [canvas-combat](#canvas-combat)-era game shipped so real players can give balance feedback.

**Gotchas:**
- (Was true until 2026-12-01; gh now has `workflow` scope.) gh token LACKED the `workflow` scope → pushing .github/workflows/*
  is rejected. The Actions-based Pages workflow exists in commit 1562af4; to enable CI
  deploys: `gh auth refresh -h github.com -s workflow` (interactive), restore the workflow,
  switch Pages source to "GitHub Actions".
- `legend-of-the-fallen-warrior` (no -web) already exists on the account: a PRIVATE 2022
  "LotFW rework in Unity" — different project, do not touch.
- Balance harness: `npm run balance` (~2 min) → balance-report.txt; first table showed
  classes within ~10% kills, mace lagging wave progression, ~20 deaths/30min (ladder climb).
  Single runs are noisy — repeat before tuning numbers.

---

## theme-and-mobile

_Dark-fantasy CSS theme overlay + mobile rules — restyle in theme.css only, never in render code_

Visual overhaul (2026-07): `public/css/theme.css` is loaded LAST from index.html and
skins the whole game with pure CSS — custom properties in `:root` (gold/parchment
palette), panel/button/tab/progress/dialog overrides, canvas arena gradient.
**Restyle there, not in render code** (render output must stay byte-identical).

STAGE MODE (2026-07): the game is now a full-viewport canvas (#stage) with a fixed
bottom #hudBar (vitals/level/gold/nav) and the main tab panes as overlay panels
(#mainPanels > .tab-pane; ui/stageUI.js adds ✕/toggle-close). Combat still runs in a
FIXED 700x280 logical world — draw() scales it via viewTransform() (clamp 0.85-2.6,
bottom-anchored) so balance is viewport-independent and jsdom sims see identity.
resizeCanvas() is DPR-aware + self-heals every 32 frames.

Key mechanisms:
- `body.pre-game` (set in index.html) hides `.container-fluid > .row` until
  `removeStartingScreen()` removes the class.
- Mobile `@media (max-width:767px)`: 40px touch targets, tooltip spans clamped to
  92vw, `html,body{overflow-x:hidden}` (legacy fixed-width tooltips caused
  horizontal scroll).
- battleCanvas draw colors were retuned for the dark bg (in battleCanvas.js itself,
  since canvas can't use CSS).
- Inventory + shop cards show inline "Rarity · ⚔ min-max / 🛡 def" line (tooltips
  useless on touch); those renderers are NOT snapshot-tested (random content).

Gotchas: `window.loadGame()` needs slot arg — `loadGame(0)` = key "EncodedSave";
no-arg hits a blocking `confirm()` in the preview. preview_screenshot times out
with the canvas loop running — verify via preview_inspect/eval instead.
Related: [canvas-combat](#canvas-combat), [dynamichtml-template-rollout](#dynamichtml-template-rollout)

---

## modernization

_Goal, chosen approach, and phase plan for modernizing the LoFW browser RPG_

Modernizing "Legend of the Fallen Warrior", an old text/idle browser RPG (HTML + Bootstrap 3 + jQuery, ~17k LOC JS across 20 global-script files, no build). Hard constraint from the user: **improve/refactor without changing gameplay or logic**; safest changes first.

Chosen direction (decided 2026-06): target **ES modules + a build step (Vite), vanilla JS, no framework**; separate data/logic/UI; reduce jQuery to vanilla. Safety net is **git only for now** — build tooling (npm/Vite/formatter) is deferred until Phase 3. No Node or Python is installed on this machine, so no local dev server / runtime verification yet; changes are verified by static analysis + the user opening index.html.

Phase plan: P0 git safety net (done) → P1 safe zero-gameplay fixes (done) → P2 pure de-duplication (done: 2a total*Bonus()→sumEquippedStat, 2b save-slot keys→saveKeyForSlot) → P3 ES modules + Vite, vendor deps, split data/logic/UI → P4 optional state-mgmt.

The equipItem/unequipItem de-duplication (the 3rd P2 target) was **deferred to P3 by user choice** — it has DOM + array-mutation side effects that can't be verified without a runtime, and a real dev server arrives with Vite in P3. Do it then, gated on smoke-testing every slot type.

P3 progress: **Node v24.18.0 + npm 11.16 installed via winget**; **Vite 7.3.6** added. P3-step-1 (commit e5f1414) wraps the *unchanged* game in Vite: all served assets (js/css/jquery/images/fonts/sounds) moved into `public/`, index.html stays the root entry with asset paths made absolute (`/js/...`). JS is byte-identical. Verified `vite dev` serves everything (200 + right MIME). Run dev with `npm run dev`.

**PATH gotcha (resolved):** winget put node on the *Machine* PATH (`C:\Program Files\nodejs\`), but Claude Code keeps inheriting a stale PATH from its launcher — **even restarting Claude Code did NOT pick it up** (the launching Explorer/terminal predates the install; only a full logout/reboot would refresh it globally, which is unnecessary). Working solutions:
- In Bash/PowerShell tool calls: prefix `$env:Path = "C:\Program Files\nodejs;$env:Path"` (PowerShell) before npm/node.
- For the **Claude_Preview MCP**: `.claude/launch.json` runs Vite via **absolute node path** — `runtimeExecutable: "C:\\Program Files\\nodejs\\node.exe"`, `runtimeArgs: ["node_modules/vite/bin/vite.js"]` — which avoids the bare-`node` shim. This works; preview_start/console_logs/screenshot all functional.

P3-step-1 verified **visually** via preview MCP: game renders under Vite, stats panel computes, console clean (only Vite HMR messages). Preview serverId changes per session.

Done since: jQuery UI **vendored locally** (commit 3dd3c22) — exact 1.11.4 (JS+CSS+13 theme images) curl'd into public/vendor/jquery-ui, index.html points local, CDN gone. Verified live (jQuery UI widgets functional, no 404s). Game is now fully offline/self-contained. Also: launch.json runs Vite via absolute node path (commit 9c70b15).

Remaining P3 work:
- ~~Deferred equip/unequip de-dup (was P2c)~~ **DONE** — collapsed into equipSlot()/setWeaponTypeFlag()/unequipItem-loop; verified live via preview (every slot equip+unequip, same/cross-subtype weapon swaps keep flags correct, no item loss/dup, console clean). All of Phase 2 de-dup is now complete.
- **ES-module conversion** — ✅ COMPLETE (2026-06-29). ALL game files are now ES modules; index.html loads only jQuery+jQuery UI+Bootstrap+`<script type=module src=/src/main.js>`. The final 8 core files were finished this session via the window-bridge — see [core-esm-refactor-plan](#core-esm-refactor-plan) for the how/why (key insight: parse-time init had to be extracted into a deferred `initGame()` FIRST; classic main.js became src/core.js to avoid the entry-name clash). Optional remaining cleanup: real import/export wiring + inline-onclick migration. Original pipeline (commit 0198a6a): `src/main.js` is the module entry (`<script type=module src="/src/main.js">` in index.html, after the classic scripts); converted files live in `/src` and are imported there in load order; not-yet-converted files stay as classic `<script>` tags in public/js.
  - **Per-file pattern (proven):** move public/js/X.js → src/X.js; its *reads* of still-global state (player, Log, monsterList, $, ...) stay bare — in a module they resolve through the global object the classic scripts populate, so NO read changes needed. Only re-expose the file's OWN publics: `window.foo = foo` for everything other code/inline-handlers call by name. Add `import './X.js'` to src/main.js, remove the classic tag, verify live, commit.
  - **Per-file RISK to check first:** files with top-level (parse-time) executable code (e.g. dynamicHtml.js runs `startingScreen()/startLogo()`; main.js runs `createEquippedItemsObject('all')`) run LATER once deferred — convert those last. Confirm no still-classic file reads the converted file's globals at parse time.
  - Faster per-file mechanics: `git mv public/js/X.js src/X.js`, then *append* the `window.fn = fn` block (no body rewrite needed). Internal-only vars stay module-local. Verify live with preview_eval (start a game + exercise the file's functions), then commit.
  - Pacing: user chose **small verified batches** (logic files first; data files + the 3 parse-time files main/dynamicHtml/professions last).
  - Converted so far (8): intervalFunctions, itemSell, potionsHotbar, battle, quest, itemDrop, save, shop (commits 0198a6a, d0e29be, 5563a09, 313cae7). Shared-state fix proven: shop's backpackStatus/statStatus are `window.*` (no var) since save.js load() reassigns them; verified by save->reload->load round-trip.
  - Remaining classic in public/js (8) = ONE interdependent cluster that must convert TOGETHER: skills, weaponMastery, monsterList, gameObjects (data objects read at parse time) + dynamicHtml, main, professions (top-level/parse-time code) + stats (central updateHtml likely called at parse time by professions). Can't be split because the parse-time files read the data files' globals during initial execution; if any stays classic while others become deferred modules, ordering breaks. Converting needs: expose ALL their functions + data objects on window, make every REASSIGNED cross-file var `window.*` (no var) — known reassigned ones: logData, playerInventory, battleTurn, number, checkBox*, hardcoreMode, monsterKillCount, checkedShopItem, the battle scratch vars in main.js, plus check monsterList (MakeMonsterList may rebuild it). Import in src/main.js in EXACT original order. High-risk big-bang; verify boot+play+save/load live and fix ReferenceErrors iteratively.
  - The remaining 9 are the trickier ones — handle carefully:
    * **shop.js + save.js** — convert TOGETHER: shop defines backpackStatus/statStatus and save.js `load()` REASSIGNS them (`backpackStatus = savegame...`). With shop as a module, that bare reassignment from classic save.js writes window.backpackStatus but the shop module's local var goes stale. Fix: in shop.js module, reference these two via `window.backpackStatus`/`window.statStatus` for read+write (or convert save.js too and share via window). potionStatus/medium/super are shop-internal (safe).
    * **stats.js** — contains the very central `updateHtml`; verify nothing calls it (or other stats fns) at parse time before converting.
    * **data files** skills/weaponMastery/monsterList/gameObjects — define characterRaces, weaponMastery, playerPassive, monsterList, itemTypes, loadingEquippedItems, defaultValues-consumers, etc. that main/dynamicHtml/professions read at PARSE time. Convert only alongside/after those consumers, or last.
    * **parse-time files** main/dynamicHtml/professions (top-level executable code) — convert LAST. Classic scripts auto-expose top-level `var`/`function` as window globals; converting a file to a module breaks its *bare* cross-file global refs (module scope) and drops its own publics off window. So each converted file needs window.* reads for externals + `window.x = x` for publics, until the whole graph is modules and inline onclick handlers are migrated. Do it gradually, leaf-first, verifying each file live.

Verify tip: preview_screenshot tends to time out (autoplaying bg audio); use preview_eval for definitive checks instead.

Git: `master` = untouched baseline; work happens on `modernize/phase-1`. See [refactor-gotchas](#refactor-gotchas).

---

## dynamichtml-template-rollout

_Progress + method for converting dynamicHtml.js render fns from string-concat to template literals_

Ongoing (started 2026-07): converting `src/dynamicHtml.js` render functions from
`html += '...' + x` string-concatenation to template literals + `.map().join('')`,
one cluster per commit, **output must stay byte-identical** (no gameplay/logic change,
per [modernization](#modernization)). Uses `+`-joined backtick segments to preserve exact bytes.

**Done (rollout essentially COMPLETE):** shop cluster (shopOther, createShopTabs,
displayShopItems, ShopBuyButtons); monster UI (CreateMonsterHtml, getMonsterTooltip);
inventory/equip (CreateInventoryWeaponHtml, unequipItemLoad); stat/skill panels
(CreateWeaponSkillHtml, checkBoxHtml, CreatePlayerSkillsHtml, activeBuffsHtml,
primaryStatUpdate, secondaryStatUpdate); character-creation/start/save (startLogo,
startingScreen, saveGameSlot, newGameSlot, loadGameSlot, EquippedItemsEmpty,
checkEquippedItemType). Dead `/*CreateMonsterHtml*/` comment block DELETED (commit ace2cd1).

**Template rollout is now 100% COMPLETE.** The 3 previously-left fns were converted too
(golden-master byte-identical): `itemTooltipTest` (combined the two identical selectedStat
branches), `checkHeroRace` + `characterCreationHtml` (template scaffold; kept the imperative
per-stat `<font>+</font>` glyph loop, caching the single heroRace[stat]() call).

**MODULE SPLIT + FOLDER REORG DONE (2026-07):** dynamicHtml.js (~1600 lines) was broken into
focused UI modules, then the barrel was DELETED and all importers point straight at the owning
module. UI modules: `uiCommon.js` (testss + String.prototype.capitalizeFirstLetter),
`monsterUI.js`, `panelsUI.js`, `inventoryUI.js` (owns itemTooltipTest, exported for shopUI),
`shopUI.js` (owns itemShop* stock arrays), `characterUI.js`. Each has its own imports +
module-scope tab state + `Object.assign(window, {onclick handlers})`. main.js side-effect-imports
monsterUI/panelsUI/inventoryUI/shopUI (+ named uiCommon/characterUI) so every window handler
registers. Circular imports (shopUI↔core, shopUI↔itemDrop, shop.js↔shopUI) are runtime-safe.

**src/ is now foldered by layer** (NOT flat anymore — old memories citing `src/core.js` etc are
stale; it's now `src/core/core.js`): `src/main.js` (Vite entry, referenced by index.html) +
`src/ui/` (the 6 UI modules) + `src/core/` (core, state, save) + `src/data/` (gameObjects,
monsterList, skills, weaponMastery, shop) + `src/systems/` (battle, itemDrop, itemSell,
professions, quest, stats, intervalFunctions, potionsHotbar). git tracked all as renames.
Tests import `../src/<folder>/<name>.js`. Verified: vite build + 15 tests + 0 eslint errors +
live reload (no console errors, all 11 handlers register). **Nothing left on this thread.**

**Golden-master verification (reusable, the key technique):** git HEAD still has the
pre-edit fn before commit, so: `git show HEAD:src/dynamicHtml.js > src/_oldDynamic.js`,
then a throwaway `test/_golden_*.test.js` imports the fn from BOTH modules, sets up real
state (MakeMonsterList / getItemType / createEquippedItemsObject / copyPlayerProperties),
runs old vs new, asserts identical. Gotchas: stub `globalThis.$` chainable (`{tooltip(){return this;}}`)
since testss() uses jQuery; capture the RAW assigned string via an innerHTML setter spy
(`Object.defineProperty(el,'innerHTML',{set})`) NOT the jsdom-normalized read-back (jsdom
rewrites malformed attrs like `"checked>` → ` checked=""`); wrap the call in try/catch and
capture anyway (innerHTML is set before trailing updateHtml()/testss() which may throw in a
bare DOM); assert rendered length to prove the loop body actually ran (empty===empty passes
trivially if both throw). Do NOT set fake `player.buffs` globally — it corrupts stat-sum
fns that other panels read; scope+restore per test. Delete `_oldDynamic.js` + the throwaway
test before committing. See [tooling-and-tests](#tooling-and-tests).

---

## jquery-reduction

_State of the \"reduce jQuery to vanilla\" P3 goal for LoFW — what was converted and what is deliberately left_

Status of the "reduce jQuery to vanilla" modernization goal (see [modernization](#modernization), [core-esm-refactor-plan](#core-esm-refactor-plan)).

**KEY CONSTRAINT: jQuery cannot be removed.** jQuery UI (`.draggable/.resizable/.dialog`) and Bootstrap (tabs, `.tooltip`, `.collapse`) both depend on jQuery being loaded, and index.html loads them. So converting `$()` calls only reduces *usage*, never eliminates the dependency — diminishing returns.

✅ MOSTLY DONE (2026-06-29). Converted the vast majority of jQuery DOM/animation/styling/event usage to vanilla, in verified commits: `253861e` render calls (.empty().append(str)→.innerHTML: shop/inventory/equip-slot); `4c255fd` disableButtons + changeGameStyling (class-set toggleClass/css → querySelectorAll+classList/style); `47a5536` battle.js + itemSell.js DOM ops (.empty/.append→insertAdjacentHTML/.innerHTML, guarded .remove/.css); `4e3e3fc` core.js notification ANIMATIONS via a vanilla `fadeLog(id, delayIn, holdMs, fadeOutMs)` helper (CSS opacity transition + setTimeout); `8f7f976` stats #skillLog (reuses exported fadeLog) + professions .parents().eq(2)→parentElement^3; `f344909` the $(document).on shop-radio handler → document.addEventListener delegation. stats.js, itemSell.js, professions.js are now jQuery-free.

TWO BUGS CAUGHT BY LIVE VERIFICATION (don't repeat):
1. **null-forgiveness**: jQuery silently no-ops on a missing selector; vanilla `getElementById(x).innerHTML`/`.insertAdjacentHTML` THROWS if x is absent. #monsterImage/#playerAnimation/#animation/monster-hp-bars/sold-items can be absent mid-combat → guard with `var el = getElementById(...); if (el) ...`. (playerAttack threw on #monsterImage after a monster was removed.)
2. **requestAnimationFrame is paused in background/hidden tabs** — using rAF to trigger a fade-in left notifications stuck at opacity 0 (invisible). Use setTimeout to kick the CSS transition instead (jQuery 1.11 uses timer-based animation, so setTimeout matches it and works in background).

REMAINING jQuery (~15 calls) — deliberately NOT converted, all genuinely must-stay or best-left:
- **jQuery UI / Bootstrap widgets** (MUST stay — they ARE jQuery): `.dialog()` + its `$(window).width/height` setup (quest.js), `.collapse()` (battle spell panel, x2), `.tooltip()` (dynamicHtml), and the `.draggable/.resizable/.dialog/.tooltip` init in index.html. jQuery + jQuery UI + Bootstrap stay loaded regardless, so these can't be removed without replacing those libraries.
- **Equip DOM-object storage** (best left): core.js `player.functions[slot] = $("#testingItem"+id)` / `.append(player.functions[slot])` / `.remove()` and dynamicHtml `player.functions[i] = $(html)`. ANALYSIS: this is VESTIGIAL — line 844's `.append(player.functions[slot])` is immediately overwritten by `CreateInventoryWeaponHtml()` re-rendering the inventory from data. Converting adds appendChild(null) null-handling risk to gameplay-critical equip code for zero visible benefit. Leave.

RECOMMENDATION: the jQuery reduction is effectively complete. The remainder requires the widget libraries or is risk-for-no-benefit. Combined with the finished ESM + Vite + full import/export work, the modernization is done.
