# Phase 4: AFK Calculation Research

**Repository:** `Cobi987/Afk-Engine-Calculator-`  
**Branch:** `JSON-extract-LITE-test`  
**Status:** Research in progress  
**Purpose:** Resolve how imported player JSON contributes to AFK calculations before selectively implementing anything in the AFK Playground.

> This document is a research tracker, not an implementation specification. A field is not considered resolved merely because its name or broad purpose is known.

## Scope and rules

1. Investigate the raw player JSON and the code that interprets or calculates from it.
2. Prefer primary game source/code where available. Use parser code and static data tables as corroboration, while identifying their limits.
3. Keep raw observations, parser interpretations, source-confirmed behaviour, derived calculations, and unresolved hypotheses distinct.
4. Do not treat Google's previous research claims as verified evidence. In particular, the proposed hidden K multiplier, 2.2× cap, cooldown weighting, and Auto-Attack effects are not established facts.
5. Do not use external player experiments, community anecdotes, or third-party experimental measurements as evidence for JSON semantics or game formulae.
6. The user's own direct-damage versus buff-only talent finding is retained as a user-established finding and must never be attributed to Google.
7. Research first. Do not modify calculator logic, the test site, or other implementation files unless separately authorized.
8. Do not add Phase 4 material to `Logbook.md`.
9. Never modify `main`, the live site, or `calculator-v0.0.1-revision` as part of this investigation.

## Evidence labels

Use these labels consistently:

- **Raw confirmed:** Directly observed in the uploaded JSON, including exact paths, types, lengths, and values where relevant.
- **Parser confirmed:** A parser explicitly reads or maps the field. This confirms parser interpretation, not necessarily the game's underlying formula.
- **Source confirmed:** Relevant game/source code establishes the meaning, conditions, or calculation.
- **Derived:** A calculation follows from confirmed inputs and an explicitly stated formula.
- **User finding:** A finding established by the user. Attribute it to the user; do not present it as a source-code discovery.
- **Unverified:** A hypothesis or claim without sufficient independent evidence.
- **Unknown:** Meaning or relevance has not yet been established.

A conclusion should state its evidence label and cite the exact source location or JSON path used.

---

# Workstream 4.1: Talent calculations

**Goal:** Establish how talent data is represented, which preset is active, how effective talent levels are determined, and how talents enter AFK calculations.

### Known starting points

- `SL_i`: current/selected talent preset data, interpreted by the Idleon Toolbox parser as current preset talents.
- `SLpre_i`: alternate talent preset data.
- `SM_i`: talent maximum-level data.
- `PlayerStuff_i[1]`: selected talent preset index, according to the Toolbox parser.
- `AttackLoadout_i` and `AttackLoadoutpre_i`: stored active-skill loadout arrays.
- The user established that direct-damage talents in the active loadout contribute to the AFK attack multiplier pool, with multiple direct-damage talents contributing. Buff-only/utility talents do not contribute through that hotbar multiplier pool; their effects are represented only when present in `BuffsActive_i`. This is a **User finding**.
- The user's live calculator contains experimental talent formulae, including Power Strike V.0.2. Treat those as the user's experimental model, not automatically as the game's official formula.

### Questions to resolve

- Exact mapping of talent IDs to names, class, tab, and talent type.
- Exact meaning and valid range of each `PlayerStuff_i` preset selector.
- Whether talent values are stored as invested levels, booked levels, or another representation in every relevant structure.
- Exact effective-level calculation and all contributors, caps, exceptions, and calculation order.
- Whether any talent bonuses are conditional on class, tab, unlock, equipment, account progression, or active preset.
- How direct-damage talents are read from `AttackLoadout_i`.
- How `BuffsActive_i` represents active buff effects and how those values enter AFK calculations.
- Whether any other talent/loadout fields affect AFK independently of the active loadout.
- Resolve the skill-array tail and index alignment discrepancies between `Lv0_i`, `Exp0_i`, and `ExpReq0_i` where relevant to talent or AFK logic.

### Required output

A verified talent-ID map; a field map for `SL`, `SLpre`, `SM`, `AttackLoadout`, `AttackLoadoutpre`, `BuffsActive`, and relevant `PlayerStuff` positions; plus a dependency/formula description with exceptions and evidence.

**Status:** In progress. Structural interpretations exist; exact calculation paths remain to be verified.

---

# Workstream 4.2: Equipment and loadouts

**Goal:** Establish how equipped items and their modifiers are represented and which of them affect AFK gains.

### Known starting points

- `EquipOrder_i` and `EquipQTY_i` are parsed into equipment, tool, and consumable groups by an external parser.
- `EMm0_i` and `EMm1_i` are candidate equipment/tool modifier structures.
- `CardEquip_i` contains 12 stored entries per character in the inspected save.
- `CSetEq_i` contains already-computed card-set stat modifier key/value data in the inspected save; this interpretation has parser/data corroboration but still needs calculation-path verification.
- `ObolEqO0_i`, `ObolEqO1`, and `ObolEqO2` are candidate personal, family, and special obol structures. Exact slot and modifier semantics require verification.
- `Prayers_i` stores equipped prayer identifiers; `PrayOwned` stores ownership/level data, according to the current parser research.
- `FoodCD_i` and related food-slot data are candidate equipped food/consumable state.

### Questions to resolve

- Exact slot-to-item mapping for every equipment group, including version-dependent or reserved slots.
- Exact meaning of quantities, empty markers, and slot unlock counts.
- How `EMm0_i` and `EMm1_i` modifiers are applied, including custom stat lines.
- Which equipment, tools, cards, card sets, obols, prayers, foods, and buffs contribute directly or indirectly to AFK calculations.
- Exact card slot functionality and treatment of padding entries.
- Exact obol personal/family/special slot maps and how reroll/upgrade modifiers are combined with base stats.
- Whether any effects are conditional on the AFK target, map, skill, class, or active preset.
- Whether equipped prayers differ from merely owned prayers in the relevant calculation.

### Required output

A complete slot map; decoded modifier schemas; and a dependency table identifying each AFK-relevant stat/effect, its source field, and its application conditions.

**Status:** In progress. Broad structures are identified; exact slot maps and AFK contribution paths remain.

---

# Workstream 4.3: Account-wide bonuses

**Goal:** Trace account progression data into character stats and AFK outputs, retaining indirect dependencies where they can change AFK results.

### Known starting points

Candidate structures already identified in the JSON include:

- Statues: `StatueLevels_i`, `StuG`
- Stamps: `StampLv`, `StampLvM`
- Alchemy: `CauldronInfo`, `CauldronBubbles`
- Atoms: `Atoms`
- Divinity: `Divinity`
- Lab: `Lab`
- Shrines: `Shrine`
- Meals and cooking: `Meals`, `Ribbon`, `Cooking`
- Cards: `Cards0`, `Cards1`
- Star signs: `StarSg`, `PVtStarSign_i`
- Post Office: `POu_i`, `PostOfficeInfo0..2`
- Other account progression: `Rift`, `Dream`, `UpgVault`, `Grimoire`, `Compass`, `Arcane`, `Holes`, `Spelunk`, `Gaming`, `Ninja`, and `Summon`.

The existence of a field does not establish that it affects AFK. Each candidate must be traced to a relevant stat or calculation.

### Questions to resolve

- Exact nested structure, index meanings, and units for each candidate system.
- Which bonuses are account-wide, character-specific, map-specific, skill-specific, or conditional.
- Which systems affect base stats, damage, AFK gain, kills, EXP, skill EXP, multikill, survivability, or other AFK inputs.
- Exact stacking rules, multipliers, additive bonuses, caps, unlock conditions, and calculation order.
- Whether the value is stored as a raw level, an already-computed modifier, a progress value, or a selection.
- Identify duplicate/derived fields so the same bonus is not applied twice.
- Resolve ambiguous structures such as `CauldronInfo`, `Lab`, and `Shrine` using actual paths and source code rather than guessed indexing.

### Required output

A source-backed account-bonus map linking each relevant JSON path to the stat or AFK calculation it changes, including conditions and stacking order. Explicitly list investigated systems that do not affect AFK, with evidence.

**Status:** In progress. Many candidate fields are identified; exact formulas and relevance remain to be established.

---

## Cross-cutting JSON audit

This audit is part of the three workstreams, not a separate workstream.

- Resolve `PlayerStuff_i[3..9]`; do not label them irrelevant merely because they are zero in this save or ignored by a particular parser.
- Complete the relevant `OptLacc` index map only where a field can affect AFK or is needed to interpret another relevant structure.
- Recheck the tail indices and alignment of `Lv0_i`, `Exp0_i`, and `ExpReq0_i`.
- Distinguish `CurrentMap_i` from `AFKtarget_i`; verify their respective meanings and whether both are required.
- Identify any other unexamined field that may feed one of the three workstreams before excluding it.

## Explicitly rejected as established facts

The following claims from Google's previous research are **not verified and must not be used as facts or implementation requirements** unless independently proven from relevant source code:

- A hidden AFK K multiplier.
- A hard 2.2× AFK cap.
- A separate uncapped AFK damage multiplier paired with a kills multiplier.
- Cooldown reduction being baked into static AFK talent weights.
- Auto-Attack changing offline AFK talent contributions.
- Any other Google-provided formula or multiplier that lacks independent source verification.

The user's own findings remain separately attributed:

- Auto-Attack before AFK has no effect in the user's tests.
- Cooldown reduction does not change the measured ratios; the ratios were invariant across different accounts.
- Direct-damage active talents contribute to the AFK attack multiplier pool; multiple such talents contribute.
- Buff-only/utility talents do not contribute through that hotbar multiplier pool; their effects are represented through `BuffsActive_i` when present.

These are **User findings**, not claims attributed to Google. Do not infer undocumented internal mechanisms from them.

## Phase 4 completion checklist

Phase 4 is complete only when:

- [ ] Relevant talent fields and calculation paths are mapped and sourced.
- [ ] Relevant equipment/loadout fields and calculation paths are mapped and sourced.
- [ ] Relevant account-wide fields and calculation paths are mapped and sourced.
- [ ] Conditional behaviour and stacking order are documented.
- [ ] Unknown fields that could affect AFK have been investigated or explicitly left unresolved with reasons.
- [ ] Irrelevant fields are excluded only with evidence.
- [ ] Raw observations, parser interpretations, source-confirmed facts, derived values, and user findings remain clearly distinguished.
- [ ] No unsupported Google claim has entered the research conclusions.
- [ ] No implementation changes were made as part of the research phase.

## Research log

Add dated entries below as findings are verified. Each entry should identify the workstream, exact JSON path or source file/function, evidence label, conclusion, and remaining uncertainty. Keep entries human-readable and concise.
