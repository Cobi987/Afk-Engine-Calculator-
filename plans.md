# IdleOn Laboratory: JSON File Breakdown
## Master Plan and Development Checklist

**Repository:** [Cobi987/Afk-Engine-Calculator-](https://github.com/Cobi987/Afk-Engine-Calculator-)  
**Target branch:** `main`  
**Feature branch currently used for JSON breakdown development:** `JSON-extract-LITE-test`  
**Feature entry point:** Player Menu → **Show me my JSON data**

---

## 1. Purpose and Core Principles

The JSON File Breakdown turns an imported IdleOn account JSON file into organized, human-readable information.

The feature must:

- Explain recognized account and character data.
- Organize information into meaningful categories and nested sections.
- Keep the interface usable on desktop and mobile.
- Preserve the original imported JSON without modifying it.
- Let users inspect the exact original JSON behind an interpretation.
- Distinguish stored values, interpreted values, and calculated/derived values.
- Preserve unknown or unmapped data rather than silently discarding it.
- Avoid presenting guesses as verified facts.

**Core principle: interpret the data without compromising its integrity.**

## 2. User Flow and Page Structure

### 2.1 Entry point

In Player Menu, provide the **Show me my JSON data** action.

When selected, show the prompt:

> Do you want a brief breakdown of your JSON file?

The user can proceed to the dedicated breakdown page or cancel.

### 2.2 Breakdown page

Requirements:

- Dedicated page within the existing application.
- Clear return/back navigation.
- Account-level categories and character-level information.
- Collapsible main categories.
- Collapsible nested sections, characters, worlds, NPCs, or other appropriate groupings.
- Expandable **Exact JSON** sections.
- Responsive layout, including narrow mobile screens.
- Avoid excessive vertical scrolling by keeping detail sections collapsed initially.

### 2.3 Consistent category pattern

Each category should follow a consistent pattern where applicable:

1. Category heading and brief explanation.
2. Human-readable interpreted information.
3. Relevant nested sections, grouped by account, character, world, or system.
4. Expandable **Exact JSON: [field or section]** containing the corresponding original JSON.
5. Clear treatment of missing, unknown, or unmapped values.

Do not force every category into a character-based layout if its data is account-wide.

## 3. JSON Reading, Normalization, and Integrity

### 3.1 Supported structures

The reader must account for the imported data being:

- A root account object.
- Wrapped inside a structure such as `parsed.data`.
- Nested in objects or arrays.
- Represented by JSON-stringified arrays where applicable.

Requirements:

- Detect and unwrap supported wrappers safely.
- Preserve character names and character indices.
- Handle missing fields, null values, and empty arrays.
- Avoid confusing a missing value with a stored zero or false value.
- Keep the original imported JSON available to Exact JSON views.

### 3.2 Data integrity

- Treat the imported source JSON as read-only for this feature.
- Do not mutate the original object while interpreting it.
- Do not silently overwrite imported account data.
- Do not discard fields just because they are not yet understood.
- Keep original stored values distinct from parser interpretations and calculations.
- Safely format nested objects and arrays for inspection.

### 3.3 Exact JSON requirements

Exact JSON sections must:

- Show the original field names and values.
- Preserve arrays, nested objects, booleans, strings, numbers, and nulls.
- Display formatted, readable JSON.
- Escape content safely.
- Support long content with a scrollable viewing area.
- Show the correct source field for the category or subsection.
- Never substitute a human-readable interpretation for the original data.

## 4. Category Inventory and Status

Status refers to implementation and user validation, not merely whether code exists.

### 4.1 Account Overview

**Status: Implemented and user-confirmed**

Current information:

- Character names.
- Character classes.
- AFK locations.
- World information.
- Map indices.

Requirements:

- Present account and character identity information clearly.
- Keep the displayed information traceable to its source fields.
- Provide relevant Exact JSON.

### 4.2 Character Skills

**Status: Implemented and user-confirmed**

Current field pattern:

| Field | Interpretation |
|---|---|
| `Lv0_i` | Skill level |
| `Exp0_i` | Current skill EXP |
| `ExpReq0_i` | Required EXP |

Recognized skill index mapping:

1. Mining
2. Smithing
3. Chopping
4. Fishing
5. Alchemy
6. Catching
7. Trapping
8. Construction
9. Worship
10. Cooking
11. Breeding
12. Laboratory
13. Sailing
14. Divinity
15. Gaming
16. Farming
17. Sneaking
18. Summoning
19. Spelunking
20. Research

Requirements:

- Show skills per character.
- Match each index to the correct skill.
- Display level, current EXP, and required EXP where available.
- Handle special values such as `-1` according to verified parser behavior.
- Include the corresponding Exact JSON.

### 4.3 Achievements

**Status: Implemented and user-confirmed**

Known source fields:

- `AchieveReg`
- `SteamAchieve`

Requirements:

- Present registered game achievements and Steam achievements separately.
- Display completion states using verified interpretation rules.
- Preserve the original arrays in Exact JSON.

Parser-specific note: `-1` in `AchieveReg` is treated as complete according to Morta1's parser. Recheck parser behavior if the mapping changes.

### 4.4 Task Board

**Status: Implemented and user-confirmed**

Known source fields:

| Field | Current interpretation |
|---|---|
| `Tasks` | Combined task data when available |
| `TaskZZ0` | Task progress values |
| `TaskZZ1` | Task rank levels |
| `TaskZZ2` | Merit upgrade levels |
| `TaskZZ3` | Task unlock states |
| `TaskZZ4` | Task points |
| `TaskZZ5` | Daily task rotation indices |
| `TaskZZ6` | Additional data; meaning not confidently established |

Requirements:

- Prefer combined `Tasks` data when available, otherwise read the individual fields.
- Handle arrays and JSON-stringified arrays where supported.
- Organize relevant details by world.
- Use collapsible world sections.
- Preserve fields whose meanings are not established.
- Include Exact JSON for the original source data.

Do not assign a meaning to `TaskZZ6` without evidence.

### 4.5 Quests

**Status: Implemented and user-confirmed**

Known source field:

- `QuestComplete` per character.

Current organization:

- World → NPC → Quest.

Requirements:

- Show quest progress per character.
- Use verified quest names and metadata.
- Display completion states and character summaries.
- Handle special cases, including reopened quests, according to verified parser behavior.
- Preserve unmapped entries instead of dropping them.
- Include Exact JSON for the original quest data.

### 4.6 World Progression

**Status: Next category; research and implementation pending**

Research checklist:

- [ ] Identify all relevant raw JSON fields.
- [ ] Find the corresponding Morta1 parser functions and metadata.
- [ ] Determine whether each field is account-wide or character-specific.
- [ ] Establish world-specific groupings and identifiers.
- [ ] Verify unlock, completion, level, and progression meanings where applicable.
- [ ] Identify special values and edge cases.
- [ ] Separate stored values from parser-derived results.
- [ ] Record unresolved mappings instead of guessing.

Implementation checklist:

- [ ] Design a clear world-oriented hierarchy.
- [ ] Add collapsible world and nested sections where appropriate.
- [ ] Present verified information in human-readable form.
- [ ] Preserve unknown or unmapped values.
- [ ] Add relevant Exact JSON sections.
- [ ] Test with available fixtures.
- [ ] Validate against the user's account.

### 4.7 Rift

**Status: Upcoming; research and implementation pending**

Research checklist:

- [ ] Identify Rift-related raw JSON fields.
- [ ] Locate parser functions and static metadata.
- [ ] Verify progression, unlock, and milestone meanings.
- [ ] Determine account-wide versus character-specific data.
- [ ] Identify special values and edge cases.
- [ ] Record unresolved questions.

Implementation checklist:

- [ ] Design the Rift breakdown hierarchy.
- [ ] Add collapsible progression sections.
- [ ] Present only verified interpretations.
- [ ] Preserve unknown or unmapped values.
- [ ] Add relevant Exact JSON sections.
- [ ] Test with available fixtures.
- [ ] Validate against the user's account.

## 5. Additional Categories to Investigate

These are research candidates, not confirmed requirements or completed features:

- Inventory.
- Account statistics.
- Character statistics.
- Equipment.
- Cards.
- Storage.
- Other recognized IdleOn systems and progression data.

For each candidate:

1. Confirm that the data exists in the account JSON.
2. Locate the parser and relevant metadata.
3. Establish field meanings and data types.
4. Determine whether the data is account-wide or character-specific.
5. Identify special cases and unknown mappings.
6. Decide whether the information is useful in the breakdown.
7. Design and implement the category only after the mapping is sufficiently understood.
8. Add Exact JSON.
9. Test and obtain user validation.

Do not add a category solely because a field exists.

## 6. Research, Sources, and Attribution

### Primary parser research source

[Morta1/IdleonToolbox](https://github.com/Morta1/IdleonToolbox)

Use the relevant parser code and metadata to investigate:

- Raw JSON field mappings.
- Parser transformations and calculations.
- Character and account data structures.
- Game identifiers and static metadata.
- Special cases and status values.

### Attribution rules

Clearly distinguish:

1. Morta1's extracted data, parser logic, and mappings.
2. The user's independent experiments and discoveries.
3. Our own interpretations, tests, and derived examples.

Credit Morta1 wherever their parser or extracted data informs a mapping or implementation. Do not attribute the user's experiments or our derived conclusions to Morta1.

### Evidence record for each mapping

Record, where applicable:

- Raw JSON field name.
- Data type and example structure.
- Meaning and interpretation rule.
- Account-wide or character-specific scope.
- Parser file and function.
- Relevant metadata source.
- Special cases.
- Confidence or unresolved questions.
- Test evidence.

## 7. Logbook and Documentation

**Research and implementation history:** `Logbooktest.md` on the testing branch.

The Logbook and this plan have different purposes:

- **`plans.md`:** intended scope, requirements, status, and future work.
- **`Logbooktest.md`:** research findings, implementation history, discoveries, corrections, tests, and commit records.
- **Application source code:** the actual implementation.

For each new category, update the Logbook with:

- Research findings and source references.
- Raw JSON fields and verified meanings.
- Parser and metadata references.
- Special cases and unresolved questions.
- Implementation decisions and files changed.
- Tests performed and their results.
- User validation status.
- Relevant commit links.

### Commit register rules

- Check the existing register before adding entries.
- Include each relevant testing-branch commit exactly once.
- Never duplicate a commit SHA.
- Preserve existing historical entries.
- Verify the register against branch history when updating it.
- A commit cannot record its own SHA inside itself; a subsequent Logbook update can record that commit.

## 8. UI and Accessibility Standards

- Keep the category layout consistent.
- Collapse large sections by default.
- Allow nested details to expand independently.
- Use descriptive labels rather than unexplained raw identifiers wherever mappings are verified.
- Keep Exact JSON visually distinct from interpreted information.
- Make long JSON readable without forcing the entire page to become excessively tall.
- Ensure controls and content work on mobile screens.
- Avoid unnecessary duplication of the same raw data.
- Provide useful empty, missing, and unknown states.

## 9. Accuracy and Transparency Rules

1. Never invent field meanings.
2. Never fabricate missing values.
3. Never silently discard unknown data.
4. Never confuse stored values with derived values.
5. Never present an assumption as verified.
6. Preserve original JSON for inspection.
7. Respect special cases found in parser logic.
8. Attribute external parser data accurately.
9. Test interpretations against actual account data where possible.
10. Mark a category as confirmed only after user validation.

## 10. Standard Development and Validation Workflow

Apply this workflow to each new category:

1. Research the relevant JSON structure.
2. Locate the parser and metadata.
3. Map the raw fields and data types.
4. Verify the interpretation and special cases.
5. Identify unresolved questions.
6. Document the research in `Logbooktest.md`.
7. Plan the category's UI hierarchy.
8. Implement the human-readable breakdown.
9. Add the corresponding Exact JSON sections.
10. Check syntax and runtime-sensitive logic.
11. Test against available fixtures.
12. Compare results with the user's actual account.
13. Correct discrepancies.
14. Record test results and commits in the Logbook.
15. Obtain the user's confirmation.
16. Update this plan's status.

A successful commit or fixture test does not by itself count as user validation.

## 11. Roadmap

### Implemented and user-confirmed

- [x] JSON breakdown entry point and confirmation prompt.
- [x] Dedicated breakdown page and navigation.
- [x] Account overview.
- [x] Character Skills.
- [x] Collapsible category and detail structure.
- [x] Exact JSON viewing pattern.
- [x] Nested account JSON extraction support.
- [x] Achievements.
- [x] Task Board.
- [x] Quests.

### Next

- [ ] Research World Progression.
- [ ] Document World Progression mappings in the Logbook.
- [ ] Implement World Progression.
- [ ] Test World Progression.
- [ ] Obtain user validation.
- [ ] Research Rift.
- [ ] Document Rift mappings in the Logbook.
- [ ] Implement Rift.
- [ ] Test Rift.
- [ ] Obtain user validation.

### Future expansion and quality work

- [ ] Investigate additional account and character categories.
- [ ] Expand coverage of recognized JSON fields.
- [ ] Review category consistency and navigation.
- [ ] Review Exact JSON coverage and source-field accuracy.
- [ ] Test missing, empty, and unusual data cases.
- [ ] Perform broader regression testing across categories and devices.

## 12. Completion Criteria

The JSON File Breakdown is considered complete when:

- All agreed categories are implemented.
- Recognized fields are interpreted accurately.
- Account-wide and character-specific data are organized correctly.
- Unknown data is retained and clearly identified.
- Every applicable category exposes its original JSON.
- The interface remains usable on mobile and desktop.
- Data integrity is preserved.
- Parser-derived information is distinguished from raw stored values.
- Research and attribution are documented.
- Categories have been tested and user-validated.
- Regression testing confirms that earlier categories continue to work.

**Final goal:** A trustworthy, organized, and inspectable view of an IdleOn account's JSON data.
