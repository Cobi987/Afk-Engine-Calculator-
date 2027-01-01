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


### 2027-01-01 | Initial landing-screen layout

**Status:** Implemented on the testing branch; browser rendering and interaction have not yet been tested.

- Added the first landing-screen hero panel to `index.html`, with the heading **"Your Idleon progress, explored."**, subtitle **"Calculate. Experiment. Discover."**, and a **LET'S GO!** link targeting the existing calculator workspace.
- Placed the Glunko Supreme idle animation beside the hero copy. The image uses the candidate Toolbox URL `https://idleontoolbox.com/monsters/slimeBz/idle.gif`; a static-image fallback is provided if it fails to load. The GIF itself remains visually unverified.
- Applied the selected Background 2 asset to the landing-screen background: `https://idleontoolbox.com/etc/bg_2.png`.
- Hid the previous title, talent carousel, carousel controls, and old library instruction visually, while retaining their markup so existing carousel-related scripts are not disrupted in this initial pass.
- Added responsive layout rules for narrower screens.
- **Affected file:** `index.html`, landing-screen markup at lines 6151–6154 and landing-screen CSS at lines 6155–6163 (line numbers at this commit).
- **Verification:** Source update confirmed on `JSON-extract-LITE-test`. No browser preview, responsive-device test, link test, or image-load test has been performed.
### 2027-01-02 | Corrected four class cutout PNG contents

**Status:** Implemented on the testing branch; image rendering has not yet been browser-tested.

- Swapped the existing image contents in `assets/class-cutouts/barbarian.png`, `divine_knight.png`, `maestro.png`, and `beginner.png` so each filename now contains the artwork for its named class.
- Applied the corresponding canonical `CharacterClass_i` mapping in `index.html`: Beginner (1) → `beginner.png`, Barbarian (8) → `barbarian.png`, Maestro (3) → `maestro.png`, and Divine Knight (12) → `divine_knight.png`.
- Updated the Player Menu class cutout mapping only; no other class mapping was changed.
- Updated `SPRITE_REGISTRY.md` to record the corrected four-file content swap.
- **Affected files:** the four PNGs above, `index.html`, `SPRITE_REGISTRY.md`, and this logbook.
- **Verification:** Source payloads were confirmed as PNG base64 data before swapping. The Git tree and resulting commit will be checked after writing. No browser visual test has been performed.


## 2027-01-02: Correct class cutout image assignments
- **Status:** Implemented on `JSON-extract-LITE-test`; live deployment not changed.
- **Affected files:** `assets/class-cutouts/barbarian.png`, `divine_knight.png`, `maestro.png`, and `beginner.png`.
- **Correction:** Restored each file to the class artwork it actually contains. The previous contents were shifted: `maestro.png` contained Beginner, `divine_knight.png` contained Maestro, `beginner.png` contained Barbarian, and `barbarian.png` contained Divine Knight. Reassigned those existing source images to the matching filenames without altering the image artwork.
- **Mapping after correction:** Beginner → `beginner.png`; Maestro → `maestro.png`; Barbarian → `barbarian.png`; Divine Knight → `divine_knight.png`.
- **Verification:** File blob identities were checked against the four original image blobs and the class ID mapping in `index.html` (IDs 1, 3, 8, and 12 respectively). Browser visual verification remains pending.
