# JSON Interpretation Logbook

## Purpose

This document is the working reference for interpreting Idleon account-save JSON in IdleOn Laboratory. It is written for future contributors and AI assistants so that interpretation work can continue consistently across sessions and accounts.

The goal is to identify what each field represents, how fields relate to characters or account-wide systems, and how the values should be transformed for display or calculation. Do not treat a plausible field name as proof of its meaning.

## Primary reference: Morta1 / IdleonToolbox

Use the following source files as the main external reference for the raw save schema and Morta1's interpretation of it:

- [Morta1/IdleonToolbox](https://github.com/Morta1/IdleonToolbox)
- [generated-firebase-types.ts](https://github.com/Morta1/IdleonToolbox/blob/main/parsers/generated-firebase-types.ts)
- [character.ts](https://github.com/Morta1/IdleonToolbox/blob/main/parsers/character.ts)

**Attribution:** Morta1's generated Firebase types and parser code are the source for the schema and parser behaviour described below. Observations made by the IdleOn Laboratory project, in-game checks, and deductions made during this research are separate contributions. Do not attribute our experiments or conclusions to Morta1.

These files are living references on the `main` branch. Re-check the current source before relying on line numbers or assuming the implementation has not changed.

## Schema facts supported by Morta1's source

### 1. Account-wide and per-character fields

The `IdleonData` type in `generated-firebase-types.ts` separates account-wide fields from per-character fields.

- Account-wide fields appear as ordinary keys, without a character-index suffix.
- Per-character fields are represented with a suffix such as `_0`, `_1`, `_2`, and so on.
- The source comment explicitly describes access in the form `idleonData[`Key_${charIndex}`]`.
- The generated type currently lists examples such as `AFKtarget_0` through `AFKtarget_9`, and `CharacterClass_0` through `CharacterClass_9`.

Do not assume that every field ending in a number is per-character. Inspect its type declaration and the parser code that consumes it.

### 2. Character index mapping

In `parsers/character.ts`, Morta1's `getCharacters` function maps over the supplied character-name list:

```ts
return chars?.map((charName: any, playerId: any) => {
```

The callback's `playerId` is the zero-based position in that list. The parser then selects raw keys whose names end in that index:

```ts
const reg = new RegExp(`_${playerId}$`);
```

Therefore, for this parser path, the suffix identifies the character's zero-based position in the character list:

| Suffix | Character-list position |
| --- | --- |
| `_0` | First character |
| `_1` | Second character |
| `_2` | Third character |
| `_3` | Fourth character |

This is a parser-backed mapping, not a guess based only on the field names. Keep the character-list order intact when associating values with characters.

### 3. AFK target example

Morta1's character parser reads the raw `AFKtarget` field for the character and derives display information from the monster data:

- `character.targetMonster` receives the raw `char?.AFKtarget` value.
- `character.afkTarget` resolves the monster name using `monsters?.[char?.AFKtarget]?.Name`.
- Related properties, including AFK type and monster face, are also resolved from that monster entry.

This demonstrates an important distinction:

1. The raw save value is an identifier.
2. The parser uses that identifier to look up reference data.
3. The displayed name is derived data, not necessarily the literal value stored in the save.

For example, if a raw save contains `AFKtarget_2: "carrot0"`, the field belongs to the third character according to the zero-based mapping. The string should be treated as a lookup key until the relevant monster data confirms its display meaning.

## Observed JSON container formats

Two valid JSON layouts have appeared in the project's testing files:

### Flat raw-data layout

The save fields appear directly at the root:

```json
{
  "AFKtarget_0": "...",
  "CharacterClass_0": 0
}
```

### Wrapped account-export layout

The raw player fields are nested under a top-level `data` property, alongside account metadata:

```json
{
  "data": {
    "AFKtarget_0": "...",
    "CharacterClass_0": 0
  },
  "charNames": [],
  "companion": {},
  "guildData": {},
  "tournament": {},
  "serverVars": {},
  "accountCreateTime": "...",
  "lastUpdated": "...",
  "savedAt": "..."
}
```

The examples above are schematic, not complete save files. Optional properties and their value types may vary.

**Important compatibility warning:** Morta1's raw `IdleonData` parser expects the raw fields object. If an input file uses the wrapped layout, inspect the wrapper and determine whether the consumer needs `parsed.data` rather than the complete wrapper. Do not silently discard wrapper metadata, and do not change the importer based on this document alone. Confirm the actual input format and trace the current importer before implementing compatibility logic.

## Interpretation workflow for future AI assistants

Follow this process for every field or group of fields:

1. **Preserve the source.** Keep the original player JSON unchanged. Work on a parsed copy or a separate derived representation.
2. **Identify the container.** Determine whether the raw fields are at the root or nested under a wrapper such as `data`.
3. **Locate the schema.** Search Morta1's generated types for the exact key and its declared type.
4. **Trace the parser.** Search the relevant Morta1 parser for reads, transformations, lookups, and output property names.
5. **Classify scope.** Establish whether the field is account-wide, per-character, or nested within another structure.
6. **Resolve references.** If a value is an index or identifier, locate the lookup table or data source before assigning a human-readable meaning.
7. **Record evidence.** Save the source path and relevant function/property names. Record the user's raw observation separately from Morta1's code.
8. **Verify in game.** Compare the interpretation with the corresponding in-game value or behaviour when possible.
9. **Cross-test.** Where possible, test another character or another account. A match on one save is not sufficient to establish a universal rule.
10. **Document uncertainty.** Mark unresolved interpretations as hypotheses and list what evidence would confirm or reject them.

## Evidence labels

Use these labels consistently in future notes:

- **Confirmed (parser):** Directly supported by Morta1's current source code or type definitions.
- **Confirmed (in-game):** Independently checked against the game.
- **Cross-tested:** Repeated successfully across multiple characters or accounts.
- **Derived:** A conclusion calculated from confirmed inputs. Show the reasoning.
- **Hypothesis:** Plausible but not yet verified.
- **Unknown:** Meaning or structure has not been established.

A parser declaration confirms the schema or parser behaviour, not necessarily every underlying game mechanic. Do not promote a hypothesis to confirmed merely because its name looks descriptive.

## Data-handling and research rules

- Never overwrite, normalize, or "clean up" the original raw JSON during research.
- Do not assume a string is plain text. Morta1's generated types note that many string values are JSON-encoded and need parsing.
- Do not assume arrays are ordinary dense arrays. Morta1 defines a `SparseArray` shape with numeric string keys and a `length` property.
- Follow parser transformations where relevant. Morta1 uses helpers such as `tryToParse`, `createArrayOfArrays`, and `createIndexedArray` for particular fields.
- Do not generalize a naming convention beyond the exact fields and code paths that support it.
- Keep raw values, interpreted values, and display labels distinct.
- Do not copy large sections of Morta1's source into this repository. Link to the upstream files and summarize the relevant behaviour.
- Re-check upstream source when the parser version or game data may have changed.

## Project research example

**Observation:** A tested account export contained `AFKtarget_2 = "carrot0"`.

**Parser-backed interpretation:** The `_2` suffix corresponds to the third character in the character-list order used by Morta1's `getCharacters` mapping. Morta1 then treats the value as a monster identifier and resolves the display name through the monster data.

**Attribution boundary:** The suffix convention and lookup behaviour above are supported by Morta1's parser. The particular value observed in the project's test save is a project observation, not a Morta1-authored experiment.

## Updating this document

When new evidence is found:

- Add the exact raw field or structure being investigated.
- Link the relevant Morta1 type and parser source.
- Explain the observed transformation in plain language.
- Separate user experiments from upstream parser behaviour and our own deductions.
- State the evidence label and remaining uncertainty.
- Preserve earlier conclusions when correcting them; explain what changed and why.

This file is a research guide, not a guarantee that every save version or importer currently supports every described layout.
