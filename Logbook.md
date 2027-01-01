# Testing Branch Logbook

**Branch:** `JSON-extract-LITE-test`  
**Purpose:** Record design decisions, implementation changes, and verification results made specifically on this testing branch.

## Working Rules

- Keep all work on `JSON-extract-LITE-test` unless explicitly instructed otherwise.
- Do not modify the `main` branch or the live site.
- Record what changed, why it changed, and the affected file paths. Include line numbers or line ranges for code changes whenever available.
- Distinguish planned work, implemented work, and verified results. Never describe something as tested unless the relevant test was actually performed.
- Do not treat an asset URL as visually verified unless it has been opened and inspected successfully.

## Entries

### 2027-01-01 | Landing-screen design direction

**Status:** Design decisions recorded; implementation not yet performed.

- Selected Idleon Toolbox background asset **Background 2**: `https://idleontoolbox.com/etc/bg_2.png`.
- Identified the Glunko Supreme companion sprite using the Toolbox sprite manifest:
  - Internal sprite name: `slimeBz`
  - Listed variants: `static`, `idle`, `walk`, and `death`
  - Candidate idle animation URL: `https://idleontoolbox.com/monsters/slimeBz/idle.gif`
  - The URL follows the observed Toolbox animation URL pattern and manifest mapping, but the GIF itself has not yet been visually verified.
- The landing-screen hero composition should place Glunko Supreme **beside the hero content**.
- The screen should be referred to as the **landing screen**, not as a "pre-homepage".
- Proposed hero copy: **"Your Idleon progress, explored."** with the subtitle **"Calculate. Experiment. Discover."**
- No site files have been changed as part of these design decisions.
