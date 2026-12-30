# Changelog

All notable changes to this mod are recorded here. Versions follow the mod's own
`manifest.json`, which is what the game reads, and each released version has a
matching git tag that an install pins itself to.

An entry has to matter to somebody running the mod. Documentation wording,
internal refactoring and test-only additions are not recorded here. Bug fixes
are, however small, which for this mod is most of the file.

Starting with this entry, an entry opens with one or more bracketed tags.
`[Visible]` marks a change a player would notice in the game or mod itself;
`[Internal]` marks one that touches only code, tooling, or a maintainer's own
workflow, with nothing for a player to see. A further tag (`[Security]`,
`[Balance]`, `[UI]`, `[Modding-API]`, `[Localization]`, `[Save-Compat]`,
`[Docs]`, `[Content]`, `[Compatibility]`, and others as they come up) names
what kind of change it is. Lists appear in this order and each is omitted
when empty for a release: Added, Changed, Removed, Fixed. Earlier entries
were not retagged.

## [Unreleased]

## 1.4.0-beta.4 - 2026-12-29

### Changed

- [Visible] [Compatibility] The mod now requires Neo Angband 1.23.0-beta.6 or later.

## 1.4.0-beta.3 - 2026-12-04

### Added

- [Visible] [Balance] **A new Combat fixes toggle (`bugfix.combatFixes`, on by default) changes which monsters hang back to shoot and which way explosions knock creatures.** Monsters that use breath and other innate attacks on more than a quarter of their turns keep their distance and shoot, where 4.2.6 made monsters that rarely used those attacks hang back (upstream dd0e40858). Explosions that knock creatures back push them away from the center of the blast instead of away from the caster, a creature at the center goes in a random direction, and bolts and beams still push away from where they came from (upstream b4fb34b36). The toggle needs Neo Angband with mod API 2.2.0.

### Changed

- [Visible] **State integrity fixes now needs a reload when switched on or off.** It wraps the rest action when the game starts, so it is the one Rules toggle that no longer applies at once.
- [Visible] [Compatibility] **Bug Fixes now needs Neo Angband with mod API 2.4.0.** The new fixes rely on rules that first appear in that API, so the mod declares ">=2.4.0 <3.0.0" and no longer supports 2.2.0 or 2.3.0.
- [Visible] [Compatibility] **Bug Fixes now needs Neo Angband 1.23.0-beta.5 or later.** An older game will not enable the mod, so update the game first. The required mod API range is still 2.4.0 up to, but not including, 3.0.0.

### Fixed

- [Visible] **When you stand with no light, you forget the walls, rubble, and doors you remembered around you, the same as when you are blind.** A character with the unlight ability keeps that memory. The fix is part of the State integrity toggle and needs Neo Angband with mod API 2.2.0 (upstream 1d2ad35a2, fc29847fd).
- [Visible] **Monster recall no longer shows a monster as fully known before you have learned all of its traits and spells.** You learn the traits recall displays when you first see a monster, and the traits about where and how it appears after you kill one. The fix is part of the State integrity toggle and needs Neo Angband with mod API 2.2.0 (upstream 29985cd05).
- [Visible] **The theft count in monster recall includes only items you stole from that monster's own drops.** The count stops at 65535. The fix is part of the State integrity toggle and needs Neo Angband with mod API 2.2.0 (upstream 9f5b723ad).
- [Internal] [Modding-API] **Commands that continue a rest are now marked as background commands (upstream 727138d71).** The marker sits under State integrity fixes and leaves rest length, energy use, completion, interruption, and random rolls unchanged. The current web client ignores the marker and keeps its own repeat memory, so pressing n after a rest still repeats the wrong command there.
- [Visible] [Compatibility] **"Level generation fixes" and "State integrity fixes" work again.** Since the mod moved to mod API 2, both groups did nothing even with their toggles on: a staircase stranded inside an unreachable vault stayed there, and the artifact creation, partial stack merge, and quiver overflow guards were skipped. The mod now requests the `engine:access` capability these fixes need to reach the game's own hooks, and a test fails if that request is ever removed.
- [Visible] **Item information uses the inspected loadout's skills for missile critical hits.** With Combat fixes on, the critical-hit figures for bows, ammunition, and throwing weapons take bow and throwing skills from the character state being shown, while combat rolls and the O-combat option are unchanged. Stock data has zero bow and throw skill coefficients, so the shown numbers rarely change (upstream 6772cd485).
- [Visible] **Forced descent no longer creates new up staircases.** With Level generation fixes on, random stair allocation skips up stairs, random placement picks down stairs, and Create Stairs fails with "Nothing happens!" on quest levels and the bottom level before moving any objects. The arrival stair and the connector stairs from the previous level stay, so a level seed reproduces the same level (upstream 27a260501).
- [Visible] **Item knowledge and monster hearing are restored when a save loads.** With State integrity fixes on, items on the floor, in the pack, worn, and in stores show learned runes and curse bonuses as soon as a living character's save loads, and a dungeon level without a saved noise map rebuilds monster hearing from the last noise source that new saves record. A saved noise map, even an empty one, is kept, scent is not rebuilt, and saves made with the fix still load with it off (upstream caff97e09).
- [Internal] [Modding-API] **Flag intersections report removed bits, and experience changes skip extra recalculation.** With State integrity fixes on, flag-intersection operations report whether they removed bits from the receiving set instead of whether the sets differed, which matters to mods that read the result (upstream 0347703f7). Gaining or losing experience without a level change no longer recalculates bonuses, hit points, mana, and spells (upstream e71cc96e8).

## 1.4.0-beta.2 - 2026-10-30

### Changed

- [Visible] [Compatibility] **Bug Fixes now needs Neo Angband 1.23.0-beta.1 or later.** The earlier 1.22.0 floor named a game that offers only mod API 1, so a player on it could be offered this mod and fail to load it.

## 1.4.0-beta.1 - 2026-10-30

### Changed

- [Visible] [Modding-API] **Runs on mod API 2 and needs engine 1.22.0 or newer.** The staircase repair and three of the state integrity guards now run through the game's own hook members. Every fix does what it did before.

### Removed

- [Internal] **Removed this repo's own Discord release announcer.** Its workflow, script and test are gone. The releases site at releases.rpgm.tools now posts each new release to the Neo Angband announcements forum.

## 1.3.0 - 2026-09-26

### Added

- [Visible] [Content] **Text and history fixes corrects 40 more of Angband 4.2.6's descriptions.** Typos, grammar and wrong facts in monster, item, spell and effect text, such as Morgoth's description giving Fingolfin's wounds as eight where the game's own artifact text says seven, and Sleep Evil saying it is resisted by confusion resistance when sleep resistance is what stops it.

- [Visible] [Content] **Six more upstream messages get a missing full stop, capital letter or apostrophe.** Messages that fill in a value, such as "That %s had no useable energy", are matched by their format, so the filled-in name passes through unchanged.

- [Visible] [Docs] **TEXT_CHANGES.md lists every text change the switch makes.** Each entry gives the upstream file and line, the text before and after, and the reason; a test keeps the list, the patches and the message tables in step.

### Changed

- [Visible] [Content] **Light of Varda and "blessed by the Valar" moved to Upstream Catchup.** Both are wording upstream itself corrected after 4.2.6, so they now ship under that mod's Post-4.2.6 text corrections; with only Bug Fixes enabled, the Priest spell is Light of Manwë again.

- [Visible] [UI] **Setting descriptions read more plainly.** The mod and rule descriptions in the mod manager are rewritten for clarity, and the Text and history description now covers everything the switch does.
- [Visible] [Docs] **The README's toggle table is easier to read.** The Level generation row, for example, now just says it changes the layout you walk around in and nothing else. The terms and AI usage policy are reworded too.

### Fixed

- [Internal] **Comments in the message table name the right upstream source files.** Four rows and one note cited the wrong C file.

## 1.2.0 - 2026-09-20

### Added

- [Visible] [Balance] **A new toggle floors a magically enhanced armour item's store price at the cheapest plain item of its own class that offers strictly more total AC, off by default.** Angband 4.2.6's own pricing formula can price an enchanted item below a plain item with more total AC, because a point of AC from a magic to-AC bonus is priced on a flatter scale than a point from the item's own base AC - a magical Studded Leather Armour (+2 AC, 14 total) prices at 266 gold, while a plain Hard Leather Armour (16 AC, no bonus) prices at 336. With this on, the enchanted item's price is floored at the cheapest ordinary item of its own class that offers strictly more AC, computed by the engine's own real pricing formula, never a second hand-written approximation of it - so an enchantment can no longer make an item a worse buy, gold for gold, than plainer, heavier armour on the same shelf. Uses the engine's new `registry:tval` `valueAdjust` seam (#179). Reported by `Prestigious-Ad-9314`.

## 1.1.1 - 2026-09-11

Internal maintenance only, nothing for a player to see: the local type mirrors
for the history and state-integrity seams are dropped now that core publishes
both directly, pnpm moves to 12.3.4 to match the rest of the family, and the
docs gained a settings quick reference.

## 1.1.0 - 2026-08-29

### Added

- A new "Borg Fixes" section: corrections to the Borg mod's own bookkeeping,
  in the same spirit as everything else here - the Borg mod ports upstream
  Angband's own autoplayer, so a defect in how it tracks its own state is the
  same kind of fix as a core one, just living in a different mod. Greyed out
  and forced off when the Borg mod is not installed, since it has nothing to
  patch without it (neo-angband#32).

### Changed

- **This version requires Neo Angband 1.2.0 or newer.** `manifest.json`'s
  engine range moves from `>=1.0.0` to `>=1.2.0`: the Borg Fixes toggle above
  works by handing its resolved flag to the Borg mod's own `ctx.flags`, a
  cross-mod propagation core only gained in 1.2.0. Installing this version on
  an older engine would show the toggle as on with nothing behind it, instead
  of the correct greyed-out-until-supported state.

## 1.0.0 - 2026-08-26

### Changed

- Tested and typechecked against engine, content and mod-sdk 0.34.2 rather
  than 0.29.0. The devDependency range was five minor releases behind what is
  actually published; at 0.29.0, core's `historyAdd` did not yet accept or
  persist the `expandUserInput` marker the Text and history toggle's raw-note
  fix (#6665) writes, so this repository's own save/reload test for that fix
  could never actually pass against the version it claimed to test against. No
  code in this mod changed - the fix was entirely the stale devDependency pin.

### Fixed

- Repeatedly dropping and picking up a stack of 40+ charged wands or staves
  next to a smaller stack of the same kind no longer drifts charges between
  the two stacks. combinePack's uneven-stack merge swapped the two stacks'
  counts whenever the stack being drained was already at its per-stack limit,
  and charge distribution truncates a fraction on every swap; repeated
  drop/pickup drifted the loss in one direction. Under the State integrity
  toggle (`bugfix.stateIntegrity`), the merge is now refused in that case
  (upstream issue #6355's residual case, never merged as its own PR;
  neostryder/neo-angband#115).
- Re-inscribing an item that moves it out of the quiver, with a full pack, no
  longer sheds an unrelated item onto the floor. The pack-overflow safety net
  that runs before every command used to shed the last item in the sorted
  inventory listing unconditionally, which need not be the item that actually
  caused the overflow - reproduced with a Small wooden chest vanishing while
  the re-inscribed item stayed held. Under the State integrity toggle
  (`bugfix.stateIntegrity`), the shed now targets the item that actually left
  the quiver (upstream issue #4666, open with no accepted fix;
  neostryder/neo-angband#116).

## 0.19.2

### Fixed

- Player notes now retain their raw input under the Text and history toggle
  (`bugfix.textAndHistory`) and expand when history is displayed. A long player
  name no longer truncates a full `/say` note or drops its closing quote from a
  saved character history or character dump (#6665). With the toggle off,
  history remains faithful to Angband 4.2.6's expanded-and-truncated entry.

## 0.19.1

### Fixed

- Reverted 0.19.0's Trident 'of Wrath' spelling correction. That change cited
  an accepted upstream commit (`f1b1626f6`), which puts it in scope for the
  `upstream-catchup` mod rather than this one - this mod covers defects with
  no accepted upstream fix. The description reads "Osse" again, matching
  Angband 4.2.6's own spelling, as it did before 0.19.0.

## 0.19.0

### Fixed

- **The Trident 'of Wrath' description spells the Maia's name "Ossë" again.**
  Angband 4.2.6 spells it "Osse", and Angband corrected that after the tag
  (commit `f1b1626f6`, 2026-07-26). Core keeps the tag's spelling, so the
  correction belongs here. This mod already rewrites that same description to
  drop a two-handed-weapon rule the game no longer has, and had been carrying
  the old spelling forward with it. Joins the existing Text and history toggle
  (`bugfix.textAndHistory`) rather than adding a switch of its own.

  **Retracted in 0.19.1: this belongs in the `upstream-catchup` mod, not
  here** - see that entry.

## 0.18.2

Added a Terms of Use and a shared Code of Conduct alongside the existing
LICENSE policy, and a README screenshot of the mod's enable prompt.

## 0.18.1

### Fixed

- The development lockfile resolved a `nanoid` version covered by an npm High
  advisory (custom generators can loop indefinitely when size is zero) through
  a transitive PostCSS dependency. `nanoid` is a development-only dependency
  not reachable from any shipped code path in this mod; the lockfile now
  resolves the fixed version.

## 0.18.0

### Changed

- **The weapon-lore text corrections (Two-Handed Great Flail, Pike, Trident "of
  Wrath" and "Mundwine") now honor the Text and history toggle
  (`bugfix.textAndHistory`) instead of always applying.** They were previously
  filed under their own section with no flag of its own, on the reasoning that
  four sentences were too minor to be worth a switch. A player who turns off
  Text and history now also reverts these four descriptions to upstream's
  wording, matching every other textual correction this mod makes: whether the
  game's text is being corrected is one decision, not several.

## 0.17.0

### Added

- **Two Tolkien-lore text corrections join the Text and history toggle.** The
  Priest spell Light of Manwë is renamed Light of Varda, and the blessed melee
  property's description changes "the gods" to "the Valar". Reported by
  `u/Dranikos`.

## 0.16.2

### Fixed

- **`manifest.json`'s own Level generation toggle still cited the old 10% figure.**
  0.16.1 corrected the README, `stairs.ts` and `plugin.ts` to the engine-measured
  0.15%, but missed the same sentence in the manifest description the player
  actually reads when deciding whether to turn the toggle on.

## 0.16.1

### Fixed

- **The Level generation section claimed the defect it repairs is 13 times more
  common than it is.** The README, `stairs.ts` and `plugin.ts` all cited 10.2% of
  floors, 53 stranded in 520, measured when this repository was created. The
  engine has since measured the same thing over 15,000 levels and found 22, or
  0.15%, all of them carrying the mechanism's signature. The old figure was real
  and did not describe inherited behaviour: its non-vault majority was the port's
  own streamer code bricking up secret doors, since fixed in the engine. A fresh
  sweep of 520 levels across depths 5 to 90 at engine 0.24.0 found 4 stranded,
  all four the up stair, which is consistent with the engine's number.
- What the section does is unchanged, and so is the reason to have it: a stranded
  floor is unwinnable without a scroll or a tunnel. It is a rare wart rather than
  a common one, and the toggle a player is deciding about now says so.

### Changed

- `plugin.js` is byte-identical to 0.16.0. All three corrections are comments or
  prose, and the build strips comments.

## 0.16.0

### Added

- **Text corrections**, a new section, on by default. Angband 4.2 has one weapon
  slot and no two-handed rule, so nothing stops a character wielding a Pike and a
  shield, and four gamedata descriptions still say otherwise: the Two-Handed
  Great Flail, the Pike, the Trident of Wrath and Mundwine. The core game keeps
  upstream's text exactly, so the correction lives here. Text only, and no
  weapon's damage, weight or slot changes.
- The section owns the whole class of defect, "the description says something the
  game no longer does", so a future correction joins it rather than adding
  another row to the options menu.
- The test derives each record reference from the real content pack rather than
  mirroring the naming rules, and asserts both directions: that the core game
  still makes the claim, and that the replacement drops it. Without the first
  half this would keep passing after core dropped the wording on its own, leaving
  a section advertising a fix it no longer performs.

### Fixed

- The install section claimed the game checks every file against a SHA-256 that
  ships inside it, and that a replaced tag or an intercepted download therefore
  fails rather than runs. The game does not do that. It records a digest of the
  bytes that arrived, which answers whether the copy on your machine has changed
  since it was installed, and cannot answer whether what arrived is what was
  published here. What the install does give is a pinned tag rather than a branch,
  so what arrived cannot change under you afterwards.
- The build section said the game's content pack and plugin builder come from a
  checkout of the game rather than from npm. Both have been published packages
  since 0.12.0, so `npm ci` is the whole setup. A sibling checkout is an override
  for developing against an engine change that has not reached the registry yet,
  and the builder's own documentation had the same order backwards.

### Changed

- Tested against engine and content 0.24.0 rather than 0.19.0. A mod tested
  against an engine five release lines older than the one it installs onto has
  been tested against the wrong thing.
- The four pinned stranded-floor seeds were re-measured and replaced. Two came
  back healthy under 0.24.0's level generation and a third changed direction,
  which is the staleness this table has always been expected to accumulate. Only
  the control assertion can detect it, because a healthy floor passes the repair
  assertion trivially, so three of the four rows had quietly stopped testing
  anything. Each replacement is measured in both directions, and spares are
  recorded next to the table so the next reseal needs no scan.

## 0.15.0 - 2026-08-15

### Fixed

- **The miscellaneous-strings toggle described itself backwards.** Its
  player-facing description said 38 messages put two spaces after a sentence
  which it collapsed to one, and gave an example. The table does the opposite: it
  holds four rows, each normalising a single space up to the double space Angband
  4.2.6 uses everywhere else, and the quoted example was not one of them. Three
  wrong facts in the one paragraph most players will ever read about this fix. A
  test now reads the row count out of the table and requires the description to
  name it, rejects the word that described the wrong direction, and checks that
  every quoted example is a real key.

### Changed

- **Six per-bug toggles became three, one per class of fix.** Choosing between
  individual defects in the C original is not a question a player can answer.
  They are now "Text and history fixes", "State integrity fixes" and "Level
  generation fixes", which is the question somebody actually has, and a whole
  class can still be switched off.
- A player who had set one of the six retired flags keeps their choice. The
  retirement is declared to the host's rule-flag rename mechanism, which folds
  the old flags into the new one with the same meaning: a class comes up on if
  anything in it was on. Turning a fix off by default would reintroduce a bug the
  player had deliberately removed, which is the larger surprise of the two.

## 0.14.0 - 2026-08-06

### Added

- `manifest.json` declares its `repository`. This is the field an import reads:
  install the mod from a `.zip` and the copy on disk pins itself to the
  repository its own manifest names. Without it an imported copy binds to
  `file:import`, and the update check has no repository to ask, so the one
  install route that does not start at a repository produced the one copy that
  could never be updated.

### Changed

- `author` is `neostryder` rather than `neostryder (RPGM Tools)`. The mod list
  already trimmed the parenthesis, and the detail pane printed the full string,
  where it read as two names for one person.

## 0.13.0 - 2026-08-01

### Changed

- The description is rewritten as short paragraphs. The previous one was long
  enough to squeeze the mod manager's list down to a single visible row with no
  way to scroll it. Nothing about what the mod does changed. The manager's own
  half of that problem is fixed in the game: the pane is capped, and a "Read the
  full description" row opens the whole thing in a viewer that scrolls.

## 0.12.0 - 2026-08-01

### Changed

- The gamedata and the plugin builder come from npm rather than from a sibling
  checkout of the game. The test suite now proves this mod against exactly what a
  third-party author would install, and `plugin.js` is built from a pinned copy
  of the builder rather than from whatever is in a neighbouring working tree,
  which is how a shipped artefact stops being reproducible.

## 0.11.0 - 2026-07-31

### Fixed

- `engine` was `4.2.x`, the upstream Angband baseline this port tracks, in a field
  that ranges over the port's own version. The game never evaluated the field, so
  the mistake was invisible; it does now, and the manifest as written would be
  refused, which means installing this mod from a fresh game would have failed.
  Now `>=0.10.0`, kept permissive on purpose: `modApi` is the exact-match gate for
  the plugin ABI, which is what makes a loose engine range the right shape here.

## 0.10.0 - 2026-07-31

### Changed

- **The mod is no longer bundled inside the game, and its source lives here.**
  The game used to ship this mod inside its own build with only the built
  `plugin.js` copied to this repository, which made this repository a publishing
  target rather than the mod's home: nothing here could be built, tested or
  typechecked on its own. The repository root is the mod folder, so
  `manifest.json` and `plugin.js` sit beside the source they come from, which is
  the pair the game fetches.
- The version was `1.0.0`, ahead of a game at `0.10.0`, and the description still
  called the mod bundled. Both corrected.

### Fixed

- The mod had never been typechecked. Its previous home was outside the game's
  `tsconfig` include list, so it was transpiled, which strips types without
  checking them. A reference to a type with no import had been sitting in the
  test the whole time.
