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


### 2027-01-02 | Restore revision navigation alongside the JSON Player Menu

**Status:** Existing revision sections and JSON account flow retained; Player Menu navigation label updated. Browser verification pending.

- Compared `index.html` on `calculator-v0.0.1-revision` with the testing branch. The testing file already contains the revision's HOME, LIBRARY, RECORDS, FORMULAE, and UPDATE NOTES navigation and calculator content, alongside the JSON account importer and character-card Player Menu. No wholesale file replacement or branch merge was needed.
- Kept the testing-only JSON importer, account state, Player Menu view, and character cards intact.
- Renamed the existing `PLAYERS` navigation button to **PLAYER MENU**, preserving the `navPlayers` ID used by the account-loading flow and retaining `assets/class-cutouts/beginner.png` as its icon. Added an accessible button label.
- The existing LOAD ACCOUNT behavior remains: with an imported account loaded, it opens the Player Menu view. The Player Menu tab also remains directly accessible in the navigation.
- **Affected file:** `index.html` (navigation markup); `Logbooktest.md`.
- **Verification:** Compared both branch versions and confirmed the revision sections already exist in the testing file. Confirmed the existing account-loading handler targets `navPlayers`. Source update committed. No browser interaction, mobile layout, or sprite rendering test has been performed. Revision branch, main branch, and live deployment were not modified.


### 2027-01-02 | Keep LOAD ACCOUNT on the homepage

**Status:** Implemented on `JSON-extract-LITE-test`; source flow inspected after update; browser verification pending.

- Corrected the loaded-account `LOAD ACCOUNT` click handler. When an account is already loaded, it now navigates to HOME rather than programmatically clicking the Player Menu tab.
- Corrected successful JSON import navigation. After the account is parsed and stored, the import flow now returns to HOME, makes HOME the active navigation tab, and leaves the Player Menu view hidden.
- The imported account remains available, the account-loaded notice is retained, and users can open the Player Menu independently through its navigation tab.
- **Affected file:** `index.html` (account-loaded CTA handler and successful import completion navigation).
- **Verification:** Confirmed both old Player Menu auto-navigation paths were replaced in source. Browser testing of import, reload/restore, and navigation remains pending. Revision branch, main branch, and live deployment were not modified.


### 2027-01-02 | Rebuild page order, navigation, and startup redirection

**Status:** Implemented on `JSON-extract-LITE-test`; source-level checks completed; browser interaction testing remains pending.

- Restored the original revision branch's navigation sequence: **HOME → LIBRARY → RECORDS → FORMULAE → UPDATE NOTES**, then appended **PLAYER MENU** as a separate testing-branch destination. The Beginner sprite remains the Player Menu icon.
- Reworked the page controller so all six destinations are managed by one navigation function. It updates the active tab, page visibility, body route classes, and saved page state together.
- Fixed startup ordering: the site now restores the saved account before restoring the last selected page. Removed the duplicate `load` / `pageshow` restoration path that could override a deliberate redirect.
- The Player Menu route remains gated on a valid loaded account. Import completion routes through the HOME navigation handler, which records HOME as the current page; LOAD ACCOUNT uses the same HOME navigation handler when an account is already loaded.
- **Affected file:** `index.html` (navigation markup, page controller, startup restoration timing).
- **Verification:** Re-fetched the updated source and checked navigation order, six-page visibility mapping, central navigation exposure, startup-after-account-restore ordering, and removal of duplicate browser lifecycle restoration. No real browser/device interaction test has been performed, so runtime behavior is not yet marked verified. `main`, `calculator-v0.0.1-revision`, and the live deployment were not changed.

- **Startup edge case:** If the user refreshes while the JSON import screen is open, startup restoration now preserves that import screen and draft instead of replacing it with the previously saved app page.
- **Latest source verification:** Re-fetched `index.html` after the final adjustment. Confirmed one page-restore definition, no competing `load` / `pageshow` restore listener, account restoration before page restoration, import-screen preservation, and the intended six-page navigation order.

## Complete testing-branch commit register

**Coverage:** Every commit reachable from `JSON-extract-LITE-test` at the time this register was assembled, through the pre-register branch head. This is a commit index, not a claim that every historical behavior was re-tested. Each commit SHA is listed exactly once. Existing narrative notes above remain the detailed explanations where available; the register supplies complete historical coverage without repeating those notes as separate prose entries.

**Unique commits indexed:** 479.

### 2026-12-28

- [`7be0807373`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7be08073731c5a8f07ed1251474d5a08edeadd0d) · Initial commit
- [`40cbcedc22`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/40cbcedc22c92e47236329485e0f3c7ed2505586) · Add files via upload
- [`b949c53705`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b949c537051a382a6fe60c3c3fd2e4acc29485e9) · Add revised AFK Engine Calculator v0.0.1
- [`0fec6e469c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0fec6e469c21aa3a7a9f8f4d6c029ede7ece1d35) · Use Star Talent classification sprite for AoS
- [`bcf562af3d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bcf562af3dad1536e0de166aa591e0198bb7c2cc) · Prepare revised calculator for GitHub Pages
- [`c5763f21bc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c5763f21bc5dd1b6cca09d44b669f58c62240e88) · Rename revised calculator to index.html
- [`571ba0e467`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/571ba0e46722f384692c2e8fe7c3a302d4981c3c) · Restore homepage, sprites, typography and LaTeX
- [`6a29ade601`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6a29ade60133a86c45befaf958fce28747378ce7) · Replace pixel fonts and clarify AoS scope
- [`c0c3e1b6c9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c0c3e1b6c9ca3ef69f2ce071599343d6d81e189e) · Shorten AoS carousel label
- [`fa46967032`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fa469670322780a6a6be0af23b8e8bba60f0d13e) · Apply Comic Sans typography
- [`6876b47c65`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6876b47c6533a5f96a78d8dfd20290f5a71cbce9) · Switch site typography to bold Arial for testing
- [`9b027eb647`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9b027eb647a31625d19a8c3573b862de1247b06d) · Repair independent Library carousel and talent details
- [`8d1a087f38`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8d1a087f386ed7f6ccf2688f5237ada966b1f7cf) · Restore LaTeX rendering and simplify Library search
- [`5913809f36`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5913809f36524f296ad73cab6a97ba805a55a38f) · Fix LaTeX strings and isolate Library view
- [`350225cf6d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/350225cf6d395704be64505bbc42f48d9cd64e6f) · Make dynamic LaTeX rendering wait for MathJax
- [`28b4a687ff`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/28b4a687ff1b0fc3b526abd10099d6612eaffaa2) · Improve single-character talent search relevance

### 2026-12-29

- [`0df9ba7fdd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0df9ba7fddcd7215cf0c820354e430bea885eedd) · Add multi-dataset Records, OCR and mobile UI upgrades
- [`ecbb469f16`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ecbb469f162b7e48fb1c2ee5e6dcfe5fb3c0a634) · Fix Records backup import syntax
- [`cab1586ee7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cab1586ee7e107aae4c0e0b227024cc674dd0e4f) · Restore Records HTML escaping helper
- [`6467cb5127`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6467cb5127e05be2486e5104aec6bf2ae55e8c3c) · Place dataset controls in collapsible headers
- [`5fec177176`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5fec1771769b9696b92734e40a6697e81294ea47) · Polish dataset naming and snapshot save control
- [`ebd3342314`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ebd33423143eacd626d5a010692298799d9331f6) · Expand formula derivation guides and fix mobile Library width
- [`f25979e8f7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f25979e8f7c22d1cf9a5295efb7996b5033689c3) · Repair formula guide script separators
- [`cd9736af01`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cd9736af01e4b4c13d8aa594a35912c433c264e1) · Correct research guide to first-person author perspective
- [`e6afa1053e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e6afa1053e304ed397b6a15ad219fda0a039352a) · Build bidirectional Library classifications and Relevant Stuff
- [`2bf8563dfa`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2bf8563dfa9e244718303be45534dd8dbca23bbc) · Fix Library navigation for linked entries
- [`aaa9042143`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/aaa9042143f882f20e2ade2bd723406d205b91cd) · Add experiment-derived EXP Converter mechanics to Library
- [`0b853c3a30`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0b853c3a300931386481e0247407e07d490b6e37) · Keep Library references limited to verified source pages
- [`a9f507cba4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a9f507cba44e35ea8d9579347914000139933c3d) · Avoid assigning an unregistered Star Talent classification sprite
- [`18517eae1d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/18517eae1d864dc1e42314cb2f350898b31a60f1) · Repair Library classifications, sprite rendering, navigation, LaTeX, and carousel registry
- [`d345341dec`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d345341dec6bfad857c22988cef3e97fab7d6854) · Correct vial sprites and add My 1st Chemistry Set library entry
- [`b4c831c3f9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b4c831c3f9a668959e11baf2e6f8be771b33a438) · Fix Forest Fibre and vial classification sprites
- [`501efbf775`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/501efbf77556e54528f3281de655858104431f8c) · Update Vial Mastery sprite URL
- [`bf99bb52c9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bf99bb52c9395885ddd800e15c58083e92ccda86) · Restore Vial Mastery sprite URL
- [`e994c7a4a9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e994c7a4a99666071a673ab9a8b5ee1e5165f977) · Exclude classifications from homepage carousel
- [`14fa27706b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/14fa27706be83a0286dab3494c959cf84d0ccaf0) · Update Sandy Pot Card sprite URL
- [`371d00d8c9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/371d00d8c9e0df53af9a0506eefd52ef5f981974) · Restore circular carousel classification badges
- [`a78fe2e6d1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a78fe2e6d16deeb19def6f78545efbf7c868d96e) · Remove redundant carousel skill labels
- [`b644aee51c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b644aee51c3b56e9761bc5e90ab83a166790fea9) · Revert circular carousel classification badges
- [`6a94544d01`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6a94544d01216cc53227a64a4fefd03cbd497f13) · Fix carousel classification icon sizing
- [`0034aaeae3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0034aaeae33866be949657e31158ea4464027bb3) · Fit carousel frame to Pot of Gold Pack sprite
- [`3a4ba0c231`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3a4ba0c23146b524bf00decfe17d0f7c3ab96284) · Update Vial Mastery sprite URL
- [`c0ef660f1d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c0ef660f1ddef35c3aa36d679f75c588cf72406d) · Update Vial Mastery cache-busted sprite URL
- [`b48920cceb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b48920ccebb9a33bc82cd76acb17516930d16532) · Fix responsive Library layout and LaTeX overflow
- [`0a6cbbefcc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0a6cbbefcc33e9b1325f39a5a07d11afcc0e8b4c) · Constrain MathJax SVG to responsive Library width
- [`ee4a48015b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ee4a48015b08eaf4b8135b4167c858df7e0c18d2) · Fix Vial Mastery sprite fallback and Chemistry Set carousel entry
- [`da201d49ad`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/da201d49ada1c1a33827aeae5cedbd5029cb92dd) · Fix carousel info buttons and fit individual sprites
- [`877c70b88f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/877c70b88fd73db0c1b87b01ef1a619d816fe847) · Use verified Toolbox sprites for Vial Mastery and Chemistry Set
- [`262c09fd50`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/262c09fd50867c4959c2cf631950aa79941271fa) · Simplify Library findings and add Exp Converter calculator
- [`aaecfc003e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/aaecfc003e52c9cdb281592c2830e97f5bb5739a) · Consolidate experimental formulas in Formulae section
- [`d338a982a2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d338a982a22bb8925ea0e087f65ba09aa343912e) · Add suffix buttons to Exp Converter input
- [`f27ef4a194`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f27ef4a194d15eaa93f8917b2e61fe2f9b6c9770) · Correct suffix input number parsing
- [`f743e3ee29`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f743e3ee29d0da822ceb10ae2a486e2061da66c0) · Place Exp Converter suffix buttons below input
- [`21fec35d00`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/21fec35d0049f2aef2a96adb6b90dfe33a54d449) · Rename Exp Converter input to Skill EXP
- [`05e50be7cf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/05e50be7cfb5eb67c8d985eabe0c0607d1812cc9) · Simplify Library General Info descriptions
- [`fda8e669d5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fda8e669d59c1c2faf1f511bd9f84325244d5182) · Separate Library classifications from relevant relationships
- [`060c116f48`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/060c116f48dfcab502b1dd6b4b4182d21ff30966) · Restore relevant classifications without false Star Talent links
- [`51aa47099a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/51aa47099a80d155d476754e4cc8e900a44b9c22) · Move gathering calculators and OCR into Library entries
- [`cf1366ed1c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cf1366ed1cb62310177293d09bd7579af903ab0b) · Remove private EXP conversion formulae from public site
- [`21dc19eb23`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/21dc19eb23c71f873a7bf37ac3a27cc4edae362e) · Highlight result initials and alphabetize Library search
- [`e3b885cb63`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e3b885cb63d9b38ef286564e3bed39ff274cb8b1) · Improve Library search filtering and highlighting
- [`d24606652d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d24606652d9f3f302c4c33095dcde9f3345f6b0b) · Fix Library search text highlighting
- [`be82123c69`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/be82123c692041fdb28e62cca9753a77ac8fb974) · Repair Library search renderer
- [`0c418d9ab6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0c418d9ab6ed85d2d89e3a052838cd25ed64b968) · Place alias filter beneath Library search input
- [`48ad1a7e60`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/48ad1a7e60542a89290124ad056eeb5a02676e69) · Correct Exp Converter conversion input and formula
- [`56307847c0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/56307847c06e6c8a8181852c6e70ec8d0fa54a4b) · Clarify passive overlevel inputs for gathering calculators
- [`a4088f5a05`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a4088f5a05e8ddae3707c457493c0e2fbcdd3dc8) · Expand EXP suffixes and add custom scientific multiplier
- [`dea89479cd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dea89479cd82b1f8f55b174a9f49d6a483af1282) · Polish custom scientific EXP multiplier input
- [`939c3d31e8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/939c3d31e85ec6ff78978b01de339eb992db8fa3) · Add on-screen scientific exponent picker
- [`b0db581159`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b0db581159cd1dbe3b4f539378845e00e3fb1efa) · Use custom EXP value as calculator input
- [`a1bf7221fd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a1bf7221fda6177ef54d4884384a25f4b83eedac) · Rename custom input label to Custom number
- [`5c1aac099e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5c1aac099eb818abac64006a1775b134bfd0defc) · Improve tablet layout and OCR calculator integration
- [`a243b86770`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a243b86770193d3c503fa5076e83a3cebb69597d) · Tune iPad calculator column sizing
- [`4c69cf3f17`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4c69cf3f173333d0f24330c86b9db4064889545e) · Fix Library search bar layout on iPad
- [`d9876604ed`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d9876604ed5c0d5d4f46e687f645a5e6d9ed4079) · Fix duplicated EXP suffixes in gathering calculators
- [`e0b896b055`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e0b896b0550891204d49643178d5f19e2f4e1f6a) · Complete Library information and references; improve responsive Records charts
- [`d61190f1d4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d61190f1d4a05f8a0ef8191dca0a01aeac4e5c14) · Use verified wiki pages for Library references
- [`ad38b8ead5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ad38b8ead501f99abfa087b44c67848d38b94113) · Clarify Library talent and vial effects
- [`9c872e983e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9c872e983e84bab25ce323898f685990b8bd89d6) · Add Class EXP/hr to Records
- [`a7d2d3bd72`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a7d2d3bd72858ed7e07326cdad65d314a0d489ba) · Fix Records chart Y-axis label spacing
- [`2eb704c528`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2eb704c528cb0511b4f27dc772154997a6d942c7) · Improve Library search ranking and mobile previews
- [`779385efec`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/779385efeca177ff20d2e0e04caea59bf785e722) · Polish Library search preview interactions
- [`f82629d639`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f82629d639586c31c8324c2f78b618c8e23a5bca) · Correct Sandy Pot EXP Converter reference
- [`7ac1b9f7ab`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7ac1b9f7ab7804d8114ca1d551e16f235730f384) · Add Exp Converter reference to Forest Fibre card info
- [`fb268c2c57`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fb268c2c57b3b924a74b3d3a7422b106e6f5c44e) · Clarify additive EXP conversion card bonuses
- [`6fd26270bb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6fd26270bb012ad1e43604005b94e4582943937f) · Fix additive card description strings
- [`0042283fe8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0042283fe8521f6e842f721b9e6a4e96cf856754) · Link additive EXP conversion cards in Library
- [`866cad12b3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/866cad12b313139baa93a57cb1a2926b17e5a609) · Show card EXP conversion bonus ranges
- [`df1753b24e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/df1753b24e07316e06384219ad080e38586f0153) · Fix HTML escaping in Library search highlights
- [`c8f691f65a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c8f691f65ac0a6c879b9109f98244631e1af6e2c) · Strip HTML markup from Library search snippets and previews

### 2026-12-30

- [`dc6452c0a7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dc6452c0a769a031c556fb7131193a30919294cf) · Add baseline activation flags and post-baseline comparisons for gathering calculators
- [`42ab48b2f7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/42ab48b2f71f88b2d14dcf27f96f21d68051784d) · Allow level-zero baseline calculations without overlevel input
- [`95bed33fdc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/95bed33fdc8e381fac33f946e0029bf4d39caade) · Show baseline indicator only after explicit zero input
- [`46b40edbd3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/46b40edbd3ff7aff81ff6d1afa253aa01f46a58e) · Remove duplicated formulas from BP, WU, and LoL calculators
- [`e1c8697ecd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e1c8697ecd89b443cf8f1d8167f87ff26a11de1a) · Update site branding to Carlos690's Idleon AFK Engine
- [`56f5bf2949`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/56f5bf29493a9ead2aba614238263311730d8f79) · Attach post-baseline results to Records and improve history chart
- [`3b70927a9b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b70927a9b963679f1895abb0e7b13c9f1243ad8) · Display attached post-baseline results in Records
- [`c524598921`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c52459892189cd301bfc804130aae712943cf2b5) · Add Calculate buttons for post-baseline history
- [`c79ab6aeb9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c79ab6aeb9ceb6c80c5bebfbec1e3ebd350e3733) · Prefer designated baseline for post-baseline history
- [`2401f620ee`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2401f620ee707ed73f32cb596b3d5c46bcd2daff) · Require Calculate button for post-baseline results
- [`b3e7931842`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b3e79318423a146d38e7404049b2895fdb8dc39c) · Use measured talent levels as baselines
- [`6b90e1502c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6b90e1502c33860690bc715dcc71affea70bb9a6) · Align Records snapshots with measured baselines
- [`6fb9b75e67`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6fb9b75e6771fbe592ce3325da8e103d658fb942) · Clarify baseline is measured at chosen level
- [`8ecde7cbc2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8ecde7cbc265a0252b1621c639a2e74865573b46) · Fix multi-calculator snapshots and streamline formula reference
- [`8e649989c7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8e649989c77e0435402b2c39059dd1aa330fb746) · Preserve all calculator inputs across Library navigation
- [`f45242be8f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f45242be8f59e77a4b8a1a0c1181f395be1d6027) · Clarify target talent level input labels
- [`cde0558030`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cde055803038558ea8a3cea7ab7b99da66cecdfc) · Move baseline match indicators outside target inputs
- [`af6790e6ee`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/af6790e6ee70416ba9ed0942692ef4ab8ffb566f) · Add site-wide refresh state persistence
- [`34d2e7152d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/34d2e7152d9119357e6c765350be82bceabdcaca) · Refine refresh restoration for Library and carousel
- [`ae4eeb823f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ae4eeb823ff26e7745cd1197cfc5e122706901ab) · Keep Formulae landing state on refresh
- [`b445c9125b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b445c9125b60e834e3846dee302386cf3ab0360f) · Preserve calculated and review outputs on refresh
- [`c216fd4c95`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c216fd4c954fab4e4cd2fc1c33503172b674bf7d) · Fix baseline status visibility and invalid baseline warning
- [`81ee4e9810`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/81ee4e9810e77206cccea0190ef19e7c8410fe88) · Reorder talent targets and add baseline-to-target panels
- [`45d1bbef49`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/45d1bbef49749d27541cf9bd43f3aa3908db87a2) · Update target level sprite hotlink
- [`3e09aa66c7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3e09aa66c7c2f63a5ef9dd85979b820ef323c717) · Restore visible calculator results and add wide baseline-target comparison
- [`d94917697a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d94917697ae948b9935c7bda40848d64d4c26359) · Keep main predictions anchored to baseline level
- [`73f301d0a0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/73f301d0a0bce69c71dfcb62019e1ea3822b2dc5) · Fix main predictions to use target levels
- [`571dc8ab17`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/571dc8ab172b7a2bd4217ae0e92dbe18b729d035) · Fix main prediction baseline raw points display
- [`cb095dcd31`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cb095dcd3117fb5a7955b76897720c8518770ef4) · Clarify zero-point baseline talent multiplier
- [`e85814e326`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e85814e32600f17760b4dca12b39e6020b1d3b84) · Remove target multiplier metrics from main predictions
- [`c6a42c6f80`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c6a42c6f80163826629fc1b8674765b13801401c) · Restyle Records charts as soft filled line graphs
- [`4bb1f6066b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4bb1f6066bcddc4ffe5c08f3d66c035184d71ab7) · Remove combined multiplier from main talent predictions
- [`47190eb398`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/47190eb398d852dffd2a5350e9cab19f62949589) · Restore live combined multiplier metric
- [`1298cd5415`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1298cd541599c40b206c276acdc1df7a51a8741f) · Revamp absolute combined multiplier across Branch A calculations
- [`4884b287f0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4884b287f0104fbb13b047c047a6380c02be67f3) · Fix baseline combined multiplier in Branch A predictions
- [`083f659c51`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/083f659c51bd54768604f8e7a7ea63f968744716) · Simplify AoS settings and apply its multiplier to Branch A
- [`cc4a6b277d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cc4a6b277d526e2be0330b0118845f54c50b3df3) · Remove obsolete AoS baseline metadata
- [`0ec9735f2f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0ec9735f2f2f24b50e7de44c106b2382317d2ddc) · Align AoS guidance with always-applied multiplier
- [`0e3286ea78`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0e3286ea78f1e82d69fabbc620a79c42bf68930b) · Exclude target inputs from main Branch A predictions
- [`9bff14c5d0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9bff14c5d06f9b502b3bd7fdce7e21a64ce56cab) · Keep target status in comparison only
- [`0c0c00eeaa`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0c0c00eeaa874b0246e76c43ad0f269212e79aa8) · Fix Branch A Records snapshots to capture baseline predictions
- [`348f87f59b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/348f87f59b02e5b771300fade2975c0b8000e88a) · Save Calc 2 results from every calculator to Records
- [`5114df384b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5114df384bfa670c87670e2672e0a06c096db637) · Preserve scroll position when switching tabs
- [`1298c2d821`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1298c2d82133cf921124c8b0e95f9b497cfce6cf) · Add Calculate buttons to main talent calculators
- [`584337d7b5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/584337d7b5a8f33c2e0f9c05b24f287fb5389c3a) · Keep Log On Logs main snapshot on baseline level
- [`bdc5f15e96`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bdc5f15e965db57d4973e2ba74c5bed951cc14e6) · Plot Records graph relative to first snapshot
- [`3d9d7b26e9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3d9d7b26e981d204516da106ee9dd0328af96daf) · Save latest calculator snapshot only
- [`07c63f136e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/07c63f136e6f37aa4ab2d1b0110dab0ad7f5eaa3) · Add talent and skill sprites throughout Records
- [`cdc97bfb77`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cdc97bfb7798687495178a8e4e03f02eacdd43c1) · Show talent and skill sprites in Records chart details
- [`f8f3053de8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f8f3053de8cba119513af3a9d2c6fbc270f0e84d) · Fix Library search toolbar flex sizing
- [`49d55c33f2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/49d55c33f2449c6754f0aec60c638811605b84f8) · Polish carousel motion and add pause/resume control
- [`3e3a4dcccd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3e3a4dcccd19fe27c88f3c50a2ae6a817c49564e) · Fix calculator skill filter buttons
- [`f77a08fb76`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f77a08fb76bcc3e2cbbd717b20890335b459ed5d) · Remove redundant homepage calculator filters
- [`0eb282eaf9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0eb282eaf92e2a016e816fd319d1a98f41ff0700) · Keep calculator sections visible after refresh
- [`87e154bb49`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/87e154bb494d18bcb70f77d3eb8e3cfee208bdca) · Remove empty homepage Library search placeholder
- [`0f9e873cf4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0f9e873cf4b28322627739925f7bda4f39936926) · Remove orphaned Library quick-links code
- [`8899d850f8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8899d850f8d7b75df2dfe23e6b4ed3e7a464be44) · Remove unused calculator mapping
- [`51474b6090`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/51474b6090be435b203a52c8c5ebef1fb0b1749d) · Remove duplicate hidden CSS rules
- [`476ce615a5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/476ce615a5fa5dcd4b84b13fc5eeccdddd26f412) · Remove unused misspellings metadata
- [`cd47ddb992`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cd47ddb992302933a65ced089a6764fe1ffd4fae) · Remove obsolete preloaded blind-test log
- [`0af0c450bc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0af0c450bc788269f3d82010be731bc97a348a54) · Add automatic Validation Labs to calculator pages
- [`2af4634448`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2af463444807256c25dd7fdf9448186a2e142365) · Label each calculator validation panel
- [`7d9ee84144`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7d9ee841446abd609b84b68d8a3fec4d8bf281fd) · Remove redundant hidden Formula Library
- [`80155b49e6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/80155b49e64a201dd6726b53a534a93a77e59824) · Rename homepage and simplify calculator headings
- [`f20d154df9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f20d154df9dcb998a1ae0e3aac5f4e3acfb4317b) · Remove redundant Vial Mastery sprite overrides
- [`d7fcdf7650`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d7fcdf7650c2213e4d18d3388f8705b2abe36878) · Preserve latest calculated snapshot across refresh
- [`2e858f4417`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2e858f4417ce77660e1a922b2e2c9acdb1c37187) · Refresh Library General Info against wiki and experiments
- [`f610bb401e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f610bb401ea541ced7420cbdc4f5132bcb09a581) · Clarify active talent effects in Library info
- [`d49d69a28e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d49d69a28edd60f6125f70a2ca3abced083414bc) · Make Library General Info neutral and impersonal
- [`53bd285278`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/53bd285278b20b3e27a0877334837419cc81b737) · Add linked references to Library General Info
- [`11baa130c8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/11baa130c89143b3c4c76134dd6d8b6a9201609e) · Fix Library link string syntax regression
- [`eae431caa6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/eae431caa63cc1d088507f7ffd8fad6d09ac3661) · Apply sprite-aware Library General Info links
- [`2d7f2ed280`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2d7f2ed2801b634698e415ee006d306fc746a300) · Link all talent references in General Info
- [`87730135eb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/87730135ebf95f99cdc87ae8562c3f4babecdffa) · Fix escaped quotes in General Info links
- [`be34d90f06`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/be34d90f06ef8af968f851f04127a0922049e9a7) · Add a legend to Records progress charts
- [`71dca522c0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/71dca522c059e80b406ef70891773df116ff5cc5) · Add per-calculator snapshot comparison summaries
- [`db0f476545`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/db0f47654525291af54d1579cbcaded873cac02f) · Improve Records empty states
- [`af14130f86`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/af14130f86748b63bc04b8cbaaa1dea44ca789e7) · Fix Records empty-state JavaScript syntax
- [`2eec3a2e4c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2eec3a2e4c2b4a531bdfe9131fb57c0ffce225c4) · Update Records calculator baselines and level indicators
- [`7e20b90a28`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7e20b90a280c3382745d6c2d4c55190a8ff3c83d) · Polish Records baseline status rendering
- [`97bac2e2a8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/97bac2e2a8f6611313ab1ebe07d9b4619c7fe9f3) · Show level change amounts in Records
- [`97f868509c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/97f868509cab9411c4830374ec7d5214731cd87f) · Match Records chart legend colours
- [`83b0a53175`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/83b0a53175034324e2ca80b5aad1943d8086a1d1) · Apply Idleon-inspired font and pixel button styling
- [`1f27178778`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1f271787786d001d1f5727dec8cb8dee4f09b9a2) · Apply pixel button styling site-wide
- [`7ce8e3f3d4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7ce8e3f3d46043e0c161cd63f131237935c583a7) · Ensure carousel controls use pixel button style
- [`e41a7a22a0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e41a7a22a01f039ff94da22814fac0730ef43fe0) · Expand Idleon pixel styling across the interface
- [`5bcfb00b2b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5bcfb00b2b5fd8f21c5e4af9309142f22a2b333e) · Preserve existing pixel sprite rendering
- [`04d17b6832`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/04d17b683220821bc3e49e89a52b38f47da7eb8e) · Refine site-wide pixel details and outlines
- [`01fac37e40`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/01fac37e40b3f171ec8146bb4f84a1a840eed922) · Add pixel-art button press animation
- [`0c33c0f384`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0c33c0f384b69b0e48af149ec3d90397416cf3aa) · Refine pixel button outlines and shading
- [`c0e900ee84`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c0e900ee84d7099e315f5e531fa01270ffcb2ffb) · Reset button styling for a fresh redesign
- [`64ff32af3a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/64ff32af3a7c7884360cc266b676d194e466f614) · Apply Calculate button styling site-wide
- [`9e0dce8e13`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9e0dce8e13f0dcb57134467fb5dd6861491eb078) · Refine universal button outline thickness
- [`a446aa4766`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a446aa4766a152e769ce47fc2e668b2929859eab) · Replace carousel frames with sprite-colour auras
- [`b98adf3d83`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b98adf3d8301715e99efc6d38cdc6766f7c7249f) · Shape carousel aura to sprite transparency
- [`3e4dcaa1e8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3e4dcaa1e8784ef526811c518059bf02e3809666) · Match carousel auras to sprite dominant colours
- [`0b39f98eb9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0b39f98eb9963a04252a8c6fd5b720f2c09a5eed) · Fix carousel aura colour interpolation
- [`79fadab40e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/79fadab40e32816f9258f6c85868f4bcf4adcec8) · Use brighter blue carousel aura fallback
- [`424f7ef098`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/424f7ef09831fa41f9d310b8041efc6906899dbf) · Apply sprite-matched aura across carousel and reposition bundle info button
- [`20fd485e97`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/20fd485e978c7a8ea37c5e63251cffce0634438c) · Restore Big Pick purple carousel aura
- [`67c696ef61`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/67c696ef61c9c41d868c557e34f58e1bdbb6748f) · Center carousel info buttons and fix sprite colour sampling
- [`160e02544c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/160e02544cf87ad2cd194ed30d18aacd5566eb8d) · Use a consistent blue aura across carousel sprites
- [`fe93cb041a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fe93cb041a2f00e30edda8019119272c2d1687cd) · Remove black underline from carousel slides
- [`bcbbaa4d6f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bcbbaa4d6f877d493916f8c1ee4aa8778c8dd4d5) · Remove inherited card shadow from carousel slides
- [`c9ca437958`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c9ca43795819f6932daf5e4bcf21c5139687454e) · Simplify Formulae noob mode with progressive explanations
- [`a8190d7f0d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a8190d7f0d9691a95f6b0c044cafd3419286a0e2) · Fix Formulae noob mode template escaping
- [`726acb4834`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/726acb4834bf10351a9d12cb8b181cb3d750af82) · Simplify EXP conversion formula explanation
- [`24009410d6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/24009410d60973f071cdaffef7341f1ec3ac14f5) · Correct EXP formula template escaping
- [`89f91f402d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/89f91f402dfdab6a282163e9689918cf4de2b1d6) · Remove mobile tap highlight from buttons and sprites
- [`d077c6d35a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d077c6d35a151b6fb0b67493676f2a71400cb185) · Render carousel info card HTML correctly
- [`fb0da52d79`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fb0da52d7951ea94dfeef11dc3986b22d50000a6) · Add clear recent Library search history
- [`d17ea74a4f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d17ea74a4f4613335d9d8de03e8bacc1e21578a0) · Add six Time Candy entries to Library and carousel
- [`7a2413e95a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7a2413e95ab1835893cd082c691aa5c2608d525e) · Add Blunder Hills statues and interactive mob sprites
- [`b6deb51d8e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b6deb51d8ec32313f6750bc8fd6275dcda5d14cf) · Link statue entries to their Blunder Hills mobs
- [`d14ca6ed90`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d14ca6ed90ba2353168469d5a52eda8517bf1c5b) · Fix mob death animation and respawn interactions
- [`3ed61168ef`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3ed61168efe6e28d58a43de83b9ae5eb6ef8a6a6) · Apply mob fade styling across carousel and Library
- [`2b78204958`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2b7820495894e4f4142bc615653d89224aa753b8) · Use shared accessible mob sprite markup
- [`3c2882250f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3c2882250f6b6f9f70be26013433981bbf4e5f49) · Fix carousel sprite initialization regression
- [`ee8a68776c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ee8a68776cc54714c552c200c54d2ffa2c75a010) · Fix inline image error-handler escaping
- [`b1c4dccca4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b1c4dccca453b96cc341543f44e9106b4298d74a) · Use sharp black text on yellow buttons
- [`08e1d02202`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/08e1d022026b19b3d8ed0ec8af900eddd02ec431) · Add Mob and Statue classifications
- [`48c3485f53`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/48c3485f5328e33fe09ecba61653db4939e46614) · Clean up General Info sprite labels
- [`f7d219c120`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f7d219c120f50ad3362ac90e6e97ea8958371f32) · Show mob animation GIFs beside labels
- [`1459adb1c2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1459adb1c25e3c2689cc09b6c34eb2162ffb8d75) · Polish mob animation sprite descriptions
- [`365841d6e9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/365841d6e9baac056ee5f21d9e3c6e86b183aeef) · Remove mob death animation Easter egg hints
- [`1235143b6c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1235143b6c2ecb1a16fa951a64232ca51def374b) · Add collapsible mob drop tables and base drop sprites
- [`9cfc1263a0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9cfc1263a030e4e9ff5c1b7d89b23f7fb8163309) · Add separate rare and mega-rare mob drop panels
- [`daf80d49d9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/daf80d49d920d6e5021f75034aa1a0d349396f91) · Fix mob drop classification syntax and filtering
- [`eece51238e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/eece51238e4dee3b70c698a9359d9139a8684f2e) · Keep all base drops in mob drop panels
- [`71e55e4511`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/71e55e451137cbef3439f885cb2127292eab9aa7) · Add all mob drop items to the Library carousel
- [`722337db6b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/722337db6b4c1c16780ea90209539e8f053e9f58) · Keep rare and mega-rare classifications distinct
- [`7dd1fe2d61`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7dd1fe2d61de13328685c60472140a974b4ef52e) · Use custom rare drop sprites with hover Easter egg
- [`9dab20684f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9dab20684f4aee0dcd816273199e3a4d4c3a5f4a) · Fix rare drop hover tooltip escaping
- [`d745a1fb7a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d745a1fb7aeb3d255345cfccff2574af63374c42) · Clarify Fur Shirt recipe unlock info
- [`feb25c4498`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/feb25c44986a947d318a501650ce92f6cf9c55f7) · Separate Fur Shirt equipment and recipe entries
- [`59c06561b4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/59c06561b4f095bbe8a7456b50d2e0fc35ec99fd) · Revamp Coins General Info and add coin formula
- [`dcfe295c8f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dcfe295c8f63181c3199365ae5480a39e7b243cd) · Hide formula mode toggle on Coins formula
- [`bb1a6b6a72`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bb1a6b6a7252d3306da106652ed5461ff6ecb4c8) · Clarify Vial Overtune coin requirement
- [`fed38b2e9f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fed38b2e9fbdfc14e958f4516b4a58202a1600de) · Improve General Info for new Library entries
- [`32b133cee1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/32b133cee14f0f34f1ad274e0d92377f3c52a1a7) · Play mob death animations immediately once
- [`fef0e9ddc1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fef0e9ddc1e6fef0d9fd67a4689fb6b08d1e9541) · Display Coins conversion in LaTeX
- [`29d4b88b05`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/29d4b88b05dd10efd597b229d8f08564d5137ceb) · Separate rare drop classifications from mobs
- [`741379a735`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/741379a735a71c09540cdea56a5a7bcd2d3124f0) · Add sprite-aware links to Library references
- [`d9591cfbfb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d9591cfbfbf25ee75d0d901ef722ec80158b2207) · Repair Library reference matcher
- [`97e6e3bfae`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/97e6e3bfae00139486ba8b78ced3ac759141bf62) · Make Library reference linking single-pass
- [`52b18c25c7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/52b18c25c702e8e43b2da32725ad76c7442dab6e) · Add missing Library reference aliases
- [`4b6a44e05e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4b6a44e05e7ccb7fadba6336dc48284a09f869c9) · Link Anvil references with its verified sprite
- [`bc3f017947`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bc3f017947eb1c0b17b4bf12d6dfcb8c8657fdca) · Finish sprite-aware external reference links
- [`b5a5f41d96`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b5a5f41d96c31d2569e96e7e2be1c01b3957b769) · Fix Library reference link generation
- [`571ab5f5fe`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/571ab5f5fe0b76e1ad7b68c0fc92a5e7d199888d) · Link main base-drop references
- [`3465943643`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/346594364349186983594f11918e18194199cc9b) · Apply sprite-aware references in Library previews
- [`e03e4bec48`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e03e4bec482683aebfd2e6295030cf9a9d8d107e) · Render sprite-aware links in Library previews
- [`20bc11b22c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/20bc11b22c311ce776b7e6e8510b84f56a6f93f9) · Link references in Library classifications
- [`e436ab7592`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e436ab7592f6dbefd5f9e6d29bcbe5bb69829850) · Cover additional Library system references
- [`38f02c47d0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/38f02c47d08c5b90b9cbc5b77f79c6b56ac73e93) · Complete Library reference matching and alias coverage
- [`4449a4d1cc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4449a4d1ccc4d1a4e2b070bb3ed68ba4efb44954) · Correct Library reference matcher escaping
- [`1c777e5cdd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1c777e5cdd47014021a3bee742baeb0b6169729c) · Link singular Vial Bonus references
- [`909572d6d2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/909572d6d280d71e3524b19e157548cf3786cca9) · Prevent false-positive Library alias links
- [`7a5405c3fb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7a5405c3fb3506cb7f0e1cf8ab765c3a272c704b) · Preserve exact wording for Vial references
- [`2349cc23d1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2349cc23d174b6aa5c4500bf1974aa2841a6c78a) · Link references in full Library related sections

### 2026-12-31

- [`23693ea872`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/23693ea8720bb435fecaa7a26777b816b919a3ba) · Add sprite classification registry
- [`9a92287944`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9a922879440456059c23cc4982f17cd33a74b79e) · Complete sprite registry classifications
- [`0e5d0e3deb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0e5d0e3deb95b47c03a9cb36cc4517de8c77e690) · Add Power Strike talent sprite to registry
- [`cf3c844fca`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cf3c844fcaec70031e3f398f8f12c34025cc19df) · Add experimental bidirectional Power Strike calculator
- [`8aef7ecc44`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8aef7ecc44bc4dc564a3cc2c121675a07b77c9b6) · Update sprite registry for Power Strike calculator
- [`2b087b2021`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2b087b2021af1176a4a739d72432409c17260d06) · Keep Power Strike calculator mounted when navigating Library
- [`08c6bb13d4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/08c6bb13d4832ad4927284b0467e67d1007b3c1c) · Enforce consecutive Power Strike coin tiers and widen calculator
- [`21a846bbff`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/21a846bbffdc982aaeb0938f26d8bec728da4f48) · Fix Power Strike coin tier sequence validation
- [`6cdf7d7d80`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6cdf7d7d8041e1ae404b6aafd2edd57ce2f03502) · Document all coin denominations under Base Drops
- [`fbf498feba`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fbf498febabb298945b9b730f882f9ad579fc0bb) · Reject repeated coin tiers and add coin sprite guide
- [`f9cd459d26`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f9cd459d264912b745b56d2a3f7d9bd3b4bf5e1e) · Make Power Strike coin selectors descend automatically
- [`4d10636a76`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4d10636a7652c17e9af2f4908d1a1e36c1819f8f) · Support Idleon suffixes in coin amount inputs
- [`0cf4a78868`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0cf4a78868ab8bcc3f12757be234b96d1ab1f3a4) · Correct Power Strike suffix input scope
- [`f6ab4b9e36`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f6ab4b9e3674debdeb0e4a1bcc45644e7c082023) · Fix whole-coin amount validation
- [`1e3cb2d09b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1e3cb2d09bbbacb43ae444e1f3eb3812619371ad) · Add Power Strike V.0.2 in-progress formula
- [`255f543ff2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/255f543ff246579e0adcf61a33f183314c78344c) · Fix Power Strike V.0.2 formula rendering escapes
- [`8d4319dc55`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8d4319dc559cb2e63fd677fcf382a876f56b5599) · Add Power Strike V.0.2 forward calculator and inverse level predictor
- [`da29fe48cf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/da29fe48cf2d993342bebdccd6cbd291f70029bf) · Clarify Power Strike level conversion and V.0.2 status
- [`dd53767348`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dd537673480d5854c8bea545ac79d268f1bdb402) · Harden Power Strike predictor validation and range warnings
- [`d68265b61e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d68265b61e4873e5792b5eb9a8988d208a8885cd) · Update Power Strike calculator labels and guide
- [`d8bf6774fe`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d8bf6774fee8c0ef096ff83226f399183a13dce9) · Add Idleon suffix support to Power Strike numeric inputs
- [`e83dd281f8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e83dd281f8e3b1be5152f51ec8bf0687b2499cea) · Allow Idleon suffix typing in Power Strike inputs
- [`8fade2377c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8fade2377c768919314316e553ed7404eeb0baed) · Replace V.0.2 copper-equivalent input with denomination fields
- [`f069a474c5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f069a474c54212be5873a1e21d1f34a61921f12c) · Fix V.0.2 denomination input layout and initialization
- [`9c94fb7830`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9c94fb783095c5bd760f8d962f27233dbae0d6e2) · Preserve Records history and save Power Strike snapshots
- [`d9598cd663`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d9598cd663248f041b3ad686e723eb3c7ecf8a5b) · Add five-type multi-series Records graph
- [`b47e23a836`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b47e23a83656969f9e006d162803be7f450498c9) · Add Records smart filters and Power Strike identity
- [`14edcea7ad`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/14edcea7ad1a66d0f3a7df9635f6f2cb812768c1) · Refine Records series selection and comparison columns
- [`4e0f6c2262`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4e0f6c2262a17d4923d9d52b9d02de55a6b8d5e7) · Add metric-aware sorting and show saved model versions
- [`d17a56016c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d17a56016c6e2749fb1542a858fb6db63f9b03a0) · Respect selected Records baseline per calculator
- [`37edb3d9c5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/37edb3d9c5eef400a203abba5ccca3c155b15184) · Fix Records EXP labels and chart left alignment
- [`ef3637f722`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ef3637f7223bd1981b51b20e88836528103ed961) · Clarify Records chart axes and baseline
- [`a62c92da01`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a62c92da015b795207383ca3ac9a7083ce6bbce1) · Fix Records chart SVG string syntax
- [`37919c9691`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/37919c9691e17f10f3561d613b68a697ea0c7c5c) · Format Power Strike Class EXP with large-number suffixes
- [`64f2ee96a1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/64f2ee96a15f7a23bf0878d1756be1f5184f86c0) · Center Records chart points when timestamps match
- [`9f4ff01147`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9f4ff01147f58350f6ca7837b590b86ea8b25d09) · Anchor Records graph to first dataset snapshot
- [`dc76df5134`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dc76df5134920db94597d98c8e1dcfb9b81729cd) · Start Records chart series at shared bottom-left origin
- [`7307c8f010`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7307c8f01084f8fb6daeb0004cb9c2d7d35168fd) · Add metric sprites and expandable Records chart
- [`34ab8b8da2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/34ab8b8da2d64fb7fd0bf4551dd6b234a8b429ad) · Fix Records chart point keyboard handler syntax
- [`8dbfd6debf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8dbfd6debf7120b9655debee1352243531087219) · Make Records graph expansion horizontally scrollable
- [`74d30afc6d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/74d30afc6d427cbb7f7727e05a1c0245ae49a4c4) · Correct Records chart point click handler
- [`c52fc69d37`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c52fc69d37e0fe6fe2ea14d9e97762def99d7ffa) · Fix Records graph keyboard handler syntax
- [`5e20920f8f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5e20920f8f665d3824fcb8491450af1a4ab15632) · Improve Records graph vertical movement
- [`e35e2181e6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e35e2181e66700b108e2483a3eedff642638af03) · Add responsive Smart Expansion to Records graph
- [`37150576d3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/37150576d38977a86fa626df1c3145617ee4cd12) · Add hotbar activation state to attack talent calculators
- [`2001e1a20b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2001e1a20b4595f54957f27c4c1c3a59d288164c) · Correct Power Strike hotbar inverse boundary
- [`3b8aa93edb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b8aa93edb942b98cedb8d1212d3f9b303b86133) · Clarify legacy Records hotbar state
- [`c783258cda`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c783258cda14b97298e1738faf004f2fa4729458) · Show all five Records metrics and group overlapping graph points
- [`beeef37c38`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/beeef37c3885eed0755ed28b9b63a04c54fb5e46) · Anchor Records graph series to first snapshot
- [`6f67fc703b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6f67fc703b05b2a597f7885a4f13b1e721b3c10e) · Align Records chart snapshots and remove stale code
- [`92afe2e6e1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/92afe2e6e14176e1a9eab242a34b0c34616aa3cf) · Repair Records graph snapshot mapping
- [`216140335e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/216140335e75652f21b81ee2e9b2532006660378) · Fix Records chart SVG clipping
- [`824a5cd179`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/824a5cd179c6e3f09996df29b98a74cdd7298b20) · Remove Records graph display and orphaned logic
- [`b8463b223a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b8463b223aaad247ea5ba95fd1dc4cded6df5cda) · Build fresh interactive Records progress graph
- [`d937abe8d7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d937abe8d765a21d979ce2af43a572cc21831b6b) · Add implementation log for fresh Records graph
- [`faf6cd0a39`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/faf6cd0a398a5f42d4ae861549d520f38797366b) · Fix Records graph sprite fallback syntax
- [`2918518f98`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2918518f98c5f46d07e6551a79ef705ab90c9a8d) · Preserve graph viewport and distinguish follow mode
- [`b3d6b9b237`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b3d6b9b23785383ff29eea8d6fa7960e93e9ab3d) · Record graph implementation refinements
- [`e5f7342aaf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e5f7342aaf668f6f611b7e1f813ad038b06ca4a4) · Connect Records graph to private Records controller
- [`3b79c5a2ee`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b79c5a2eeb74967b52379d0a58b24f32cbd5617) · Log Records graph controller integration and validation
- [`ca65035af4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ca65035af4d0816c0af40caa1150dcd18e39d41c) · Restore previous Kills/hr skull sprite
- [`ad5921116f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ad5921116fece45170bd8f8c8bdd3a080a8831a6) · Log restored Kills/hr sprite reference
- [`9df55303d7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9df55303d793c78f98d284f408921cacf5505f9f) · Separate Records graph series by calculator type
- [`e2dec81c1a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e2dec81c1a818e7e278294a6348b99432869763d) · Document Records graph series integrity fix
- [`87ea5bbaaf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/87ea5bbaaf7c256807b3358146ce599d1c81dd48) · Restore readable text in Records datasets
- [`85fb5aae0b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/85fb5aae0b15df08b1ec46134f6f5ce4b9a73d41) · Document Records dataset text contrast fix
- [`b47b64f3d1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b47b64f3d18ad4d62db40f7a7b98625f957d1b5f) · Correct Records graph metrics and add scrollable history playback
- [`40c6f313b2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/40c6f313b20b393882e5ae47b681297ce9a13950) · Correct history animation clip coordinates
- [`7ecf7cf594`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7ecf7cf594b5a21ebc3bb69aff6223ef7df9b106) · Log Records graph scrolling and playback improvements
- [`af5b1cdec7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/af5b1cdec7e12d89407fe8b322ccbb4ceb832313) · Guard history playback when no graph series are available
- [`3d6b715ea9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3d6b715ea93cce6cce52fe746b22091f44cc0a7e) · Note history playback availability guard
- [`61b817eff2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/61b817eff2a8d9d88ef80245d47e370794cf8b7c) · Align all Records graph baselines at one shared origin
- [`f9b96bfa48`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f9b96bfa4898bcd3af4818bd5b3da7649e77a7af) · Document shared Records graph baseline origin
- [`721d3c9a4d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/721d3c9a4d3e3d0c60be9f53a9fe530de1527377) · Anchor Power Strike graph to unequipped PS0 baseline
- [`e2c00aa572`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e2c00aa5724b0282db5a273d8e76802dcd7d09fe) · Document Power Strike PS0 graph baseline
- [`214c8eeb0b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/214c8eeb0b681d0021d14196433128530e522f9d) · Allow zero Power Strike level input
- [`d9515bec2c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d9515bec2c1f4fb0a39210b54b2851ce3d46c2ab) · Document Power Strike zero-level input fix
- [`4ce305802a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4ce305802afab79a64b0a79ba2cd8889753722b8) · Fix Records graph null gaps and Y-axis clipping
- [`552087c4f5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/552087c4f584720d42c491cab2530184405b38b2) · Document Records graph rendering fixes
- [`c3ab5fcf5c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/c3ab5fcf5cd1eac5cf2c6b0f862ce331c2f23910) · Refine Records graph Y-axis padding
- [`4e473eb72b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4e473eb72b9210643fa8232c70f40ce71074e701) · Document Records graph Y-axis padding refinement
- [`061330f344`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/061330f34417f6236456cb7d5641fd5b1920159d) · Clean up Blunder Hills mobs and add secret slayer badges
- [`4b8d83bc72`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4b8d83bc7229ae217f437fbd621d47f1a8c3fb15) · Fix one-shot mob death animation loading
- [`b2dcea0f5b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b2dcea0f5b21ad8c160183c9cb741e344c56f5a6) · Log Blunder Hills mob cleanup and secret badges
- [`0c3261d06c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0c3261d06c0420a651fe43f79140da7df6c8b5c5) · Restore Blunder Hills mob main base drops
- [`f5d19eb3c4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f5d19eb3c4b97224bc3bb180280a841f682a477e) · Log Blunder Hills base-drop restoration
- [`3b9c8ef6f1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b9c8ef6f19c953fcefbb26839aff4394a505440) · Standardize Library General Info references
- [`431935e9eb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/431935e9eb2150cd4114dcb5fb567f8353769573) · Log Library General Info reference formatting
- [`af87987307`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/af87987307623857a95f611c49591e72284abc63) · Add files via upload
- [`9378da4f9a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9378da4f9a6621034150a45e56076fc3d6f831cf) · Add files via upload
- [`5bddfd2aca`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5bddfd2aca9204ffc5029cad6ff1235a2cce3b0d) · Organize Pixel Game font files
- [`dd6afbde88`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dd6afbde88d6d2a23b19ab2602dbdb7d8129740f) · Temporarily test Pixel Game as primary font
- [`873251d338`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/873251d3383254505e82150993e9b206b3df40b4) · Log temporary Pixel Game font test
- [`b2173d71c0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b2173d71c0a4af9f3027b20c4a22fe442895c7fa) · Revert ineffective Pixel Game font test
- [`249505ac3f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/249505ac3f6b09a0aede06d59a183eb2c95808bd) · Log Pixel Game font test rollback
- [`e9ff56fe26`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e9ff56fe26098ec0b4c5667edda64361a317a616) · Temporarily test Pixel Game Extrude font
- [`52d98049d3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/52d98049d3b4c0b1368f432e2eea9cdccab30fd2) · Log Pixel Game Extrude font test
- [`3d5ac88cc8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3d5ac88cc81dac4cea51fe82c38fca5f5cc0d899) · Fix CSS overrides blocking Pixel Game font
- [`fe1945d59b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fe1945d59b5e7dcd73d48b7dd335617482c5ad26) · Log Pixel Game font override fix
- [`72a4b4cc0c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/72a4b4cc0c8a14c8063fb0a36427ec38f9479550) · Revert unreadable Pixel Game Extrude test
- [`9d09c6a257`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9d09c6a2571aece4afdc75bf548900df7a0a1157) · Log Pixel Game Extrude test rollback
- [`f8592b46b7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f8592b46b7250f4ae18b86b8132b07dcb4b098e1) · Remove unsuitable Pixel Game font: Pixel Game.otf
- [`88d2751f30`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/88d2751f30eb42de2bbc6ee24c2170d3dbe77df8) · Remove unsuitable Pixel Game font: Pixel Game Extrude.otf
- [`76e7710c03`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/76e7710c03db01c93e6d0932a6784fd46d8e845e) · Remove Pixel Game font archive
- [`4fd65497ba`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4fd65497ba7b9b2d90c21ea5cee4ddda2f9578ac) · Delete Pixel Game font licence file
- [`2311bc2913`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2311bc29134e1ba4f4fe9aca57397cadfead5195) · Apply Pixel Operator typography site-wide
- [`e5528bce06`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e5528bce06fc72c5eb7c9659a706901523418283) · Fix Pixel Operator cascade across all site styles
- [`546e4ee894`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/546e4ee89426c7796194bef0264bec029a6c7677) · Fix Pixel Operator cascade priority
- [`e8d52ae5e5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e8d52ae5e56e4a0068a2fecab674dcf0f9694cc7) · Document Pixel Operator cascade correction
- [`6a1e1c7372`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6a1e1c7372795a399e2757a5ca1a20ca372ae373) · Clarify Pixel Operator logbook change locations
- [`a516825b67`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a516825b67ab89d5120f6fafa6a51952f258717c) · Fix embedded Pixel Operator font URL formatting
- [`387df9b986`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/387df9b98625e71fac4ee57afafeae83f6ba5b50) · Document Pixel Operator font loading fix
- [`490610bc08`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/490610bc084db29e91729813a62a5162245a6269) · Remove quest-only items from mob base drops
- [`5ee6adf4b6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5ee6adf4b6483feaffccd4623f61fd989c278555) · Document quest-only mob base drop cleanup

### 2027-01-01

- [`d1b64346f4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d1b64346f4a2942aed811e6a9172bca8a89b91eb) · Update print statement from 'Hello' to 'Goodbye'
- [`72d90adacf`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/72d90adacf6eabac5a51ffb066e8a534374619fb) · Add Phase 4 AFK calculation research plan
- [`faa0c86c6f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/faa0c86c6f5c7d2d0d8316144cb1457d517c94cd) · Sync test index with latest calculator site
- [`a8217cdb6d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a8217cdb6d682222b466ef9c352d2933872f6728) · Create assets folder
- [`78cdedd527`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/78cdedd527589145962e8b83a2a793509b66f632) · Create assets folder
- [`72992d829e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/72992d829e41d4d7d7e7f4bd59b6509f29a23867) · Create testing branch logbook
- [`ade42fcb27`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ade42fcb2732602071cd10e64c5fcc7cab0d5122) · Rename testing branch logbook
- [`f808992722`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f80899272253af12ddd634aa82dbf33b76b540a4) · Remove old testing branch logbook filename
- [`0caffc35d2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0caffc35d2830bfc74340c673dfacd6c024d6822) · Add initial landing screen layout
- [`415c3ea095`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/415c3ea095e28288c61dba3f9192af2dbcca4a3d) · Log initial landing screen layout
- [`b2d9ec937a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b2d9ec937af9c5cecd7354239f7afbf7edd5f608) · Update landing hero copy
- [`b9faa61d92`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b9faa61d92ccb6cb712d7b77bc50f3d294da7c01) · Build Phase 2 save-data import transition
- [`95a21bfade`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/95a21bfadebcce3086304fcc928ebebd7dad2e8b) · Fix landing CTA with native hash navigation
- [`682377fc7b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/682377fc7bdc05bebb686fc1bf3a40aa0407e50c) · Adjust landing screen to bottom 75% panel
- [`2152ee6029`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2152ee6029530e21a014d8645104fd40f5ecdf28) · Rename landing page to Idleon Laboratory
- [`ee3e41e3a8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ee3e41e3a8d3b56bf98a8fd4c0940550747339ca) · Expand landing panel to full screen with translucent background
- [`7b554f1263`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7b554f126374777c9ff636238e9730899d13f3eb) · Hide navigation on landing screen across mobile layouts
- [`5e2eec6d28`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5e2eec6d287c32c7a2ccff0d47d5891251321876) · Rename import destination to Lab
- [`323869af87`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/323869af87143eb3098177bbb1e16c2246455bc4) · Add sprite registry to testing branch and catalogue new assets
- [`b526daaa77`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b526daaa770e163b7a1f2e34f851d35f05c584d9) · Add seven world background assets
- [`ed6d918032`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ed6d918032e3e708fa808aacfa70a2157f184658) · Create .gitkeep
- [`2d70bac27f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2d70bac27f6807a2b7107f9aab2dc10e1c27915c) · Add files via upload
- [`bc26c53d0b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bc26c53d0bd5429743203d712bc261a2c01753a1) · Restore files lost from testing branch tree
- [`a1a9d173ce`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a1a9d173ce34f56d58c2988169c8c620fd97197b) · Refine save import screen with pixel UI
- [`89ae9766f3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/89ae9766f3a42ec5f2f5247244c13f804d8b03a6) · Add static JSON account import and Glunko loading screen
- [`34ad7f817b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/34ad7f817bda3b14f292f173e556fdf41e4acce3) · Add imported-account Player Menu and fix homepage redirect
- [`32b3f18ff6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/32b3f18ff6529347290974ec4666526382c8768e) · Harden Player Menu activity rendering
- [`cf7815b51d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/cf7815b51d060b043654c5514e185c660d9424b8) · Escape imported character labels in Player Menu
- [`9318b08acb`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9318b08acbb1e9adb85ed51dfc9464d77f390cc3) · Fix import completion homepage transition
- [`e9a31f4790`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e9a31f4790ebdb973ee307a53cc8747057585606) · Make homepage CTA open imported account
- [`f7b6ca3ae3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f7b6ca3ae357505fd49221976c9918644f37c333) · Add files via upload
- [`215b55c7c8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/215b55c7c841f3ffd4f06e407223d437116b9456) · Register all uploaded class cutouts and polish player cards
- [`b1d7e423ee`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b1d7e423ee9c0889f603508d3da5a0205dd2e69b) · Document Player Menu class and activity sprites
- [`193c137a53`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/193c137a533b689d79e90326350fc1670803e603) · Correct world backgrounds and register exact AFK target sprites
- [`4f9806b8aa`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4f9806b8aa1e5b8b8681dc87f1c8205f0ed4ecfc) · Remove incorrect generic activity sprite fallbacks
- [`a57a9a6178`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a57a9a6178fb6e5890467c44d900d70e39c147cd) · Add files via upload
- [`847c949f7c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/847c949f7c8ed44ab793c364e1919b59dbce8fff) · Replace 19 Player Menu class cutouts
- [`18fdadd154`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/18fdadd1544f2f0082a126095643f24cc58beb4f) · Normalize Player Menu class cutout sizing
- [`fa6bd47fdc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fa6bd47fdc54f866e8d00ef38c770326d0897693) · Separate account import page and reduce interface lag
- [`79e5cfd82c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/79e5cfd82c3cb754bd9eda6a5aa6d9774bfbc263) · Optimize Player Menu rendering for mobile
- [`e6ac1e8f47`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e6ac1e8f47d7a11f1332fec643aed834f3be4caa) · Correct Maestro and Divine Knight cutout mapping
- [`1ebfdc4c46`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1ebfdc4c46f42293ebce088574af61009e4ec140) · Correct four class cutout asset assignments
- [`695b708e8c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/695b708e8c2d30b8554486b693d513ceda58810d) · Add saved character names and refresh page restoration
- [`efeff41109`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/efeff41109692b646101d65153ce10e8eb70077e) · Polish optional character name section
- [`52d7706bcd`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/52d7706bcd20ccfde051160064c4a33896502265) · Make active page restoration persistent across refresh
- [`7d37ad74f1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7d37ad74f199e5e3798c7264206789582cdfe5cb) · Open player workspace after account import
- [`901b6db422`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/901b6db42219de9b8da96c1808c6b4511d83366f) · Position account control at right edge of navigation
- [`3b4a70a234`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b4a70a23481f419b1ca9e5aa0a276c5bd40b205) · Merge calculator revision into LITE testing branch
- [`e6a981ff9e`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e6a981ff9eb023c5484e9c21034877588e3ecf4f) · Restore complete LITE application tree after merge
- [`fa2d9aedb2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fa2d9aedb23ddbf77dab51f4653d0c13b5c3aabe) · Restore saved page before first visible paint
- [`7f19007a91`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7f19007a91d1bc7d63ec0c0b08f9603dc21bc924) · Persist imported Idleon account across browser sessions
- [`f634c1d2b4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f634c1d2b4d4f16b2625e8f7e33de98d3bc61893) · Merge complete Idleon Laboratory testing branch
- [`ee0eaed7ca`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ee0eaed7ca063f8fc84d740f02483d9074f4af12) · Revert accidental testing-branch merge from main
- [`2f3e269eec`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2f3e269eec1ebe90b964a8f048bdd33db5377879) · Merge restored live-site revision into testing branch
- [`7f0a254398`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7f0a2543980e0ea9dffd9f72f35c22f5098c3e77) · Return to landing page when no account is loaded
- [`1c34971eb1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1c34971eb1e2812140e31fd45a25fcf858ee50cf) · Correct class cutout PNG filenames
- [`fc278a87e1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fc278a87e1889ddd3500200423995f31d4764842) · Correct class cutout image contents and registry
- [`d91cd5d2a0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d91cd5d2a09287845ec3d4ec8f434dd9c0ac9564) · Document sprite finding method in registry
- [`666e8f1ed6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/666e8f1ed61f494f1868cc80581916fd42f483f3) · Add actual sprite names and animation labels to registry
- [`158f7ff108`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/158f7ff10855779554765fc2b304f0394207842f) · Correct swapped class cutout images

### 2027-01-02

- [`e9fb44a1a9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e9fb44a1a9e9b1af10dfed61323acdf4540769c5) · Label navigation tab Player Menu
- [`a5c109e311`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a5c109e311ca74af6855ddcb01916ea4d2fb9004) · Document revision and Player Menu integration
- [`e7cc7e7bd9`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e7cc7e7bd926e0c9cca11e3fea1d316c29f48c59) · Keep account loading on homepage
- [`7336a46981`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7336a4698125d9be7bccb31ea07ace1ed63002f5) · Document homepage account loading behavior
- [`4058cb3334`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/4058cb3334a78e581a89b2c6baf1468825e16caa) · Align account button target with homepage
- [`789dc6e3d3`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/789dc6e3d32e15ea76eb8f6520b7b98abd86661c) · Fix page order, centralized navigation, and startup redirects
- [`798810b51f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/798810b51f01c78c3b53b6f627ec7913d54e3fb8) · Clean up centralized navigation markup
- [`dd706726c6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/dd706726c6c0938a3893e13287cb10d77332b1d9) · Remove obsolete page restoration path
- [`2f42f0f932`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2f42f0f932566d12b0ff4ef3bb134e0f02efee98) · Document page navigation and redirect rebuild
- [`154273ce4f`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/154273ce4fd1e7b5fbf910ba02f6d7a806c7a9a0) · Preserve import screen during startup restoration
- [`9d26dd5619`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9d26dd56196ebc37639dda7e3660d93aa098119e) · Record import-screen startup edge case verification
- [`e89c05d9ef`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e89c05d9efd010cba1ddf837a4c20e2a9fc0fb90) · Prevent Player Menu from hijacking startup navigation
- [`a53a281a90`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a53a281a90b65575c9e4c69517c006087dd71cc7) · Separate landing page from main carousel home
- [`b8d814279a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b8d814279ac0b9202982d8cc49cb20ef975b79ee) · Migrate saved homepage state to landing entry
- [`1907dc57d1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/1907dc57d1e65acb3d0aed0a1aea6d68db736fc6) · Fix navigation visibility on carousel home
- [`462817bd5c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/462817bd5c3f0a63f832030507b805dd731c5afc) · Rename visible branding to IdleOn Laboratory
- [`63f77237dc`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/63f77237dc923727242d79e6a91474578228ac74) · Correct four swapped class cutout images
- [`fc1c82b039`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fc1c82b039516aff6ae3ec30edcf26c0bbf71247) · Rename class cutout files as inspected
- [`57833e67d2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/57833e67d214a8606176c7b79fa42254027d57fb) · Anchor class cutouts to card bottom corners
- [`fe8c22d909`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fe8c22d9090b5894e7f01e20bd73cee1f4f56e3a) · Add responsive phone landscape layouts across the site
- [`0a34bd052c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/0a34bd052c2eefcdc101631863e2de1395b3552f) · Refine Player Menu navigation and settings
- [`711cb4e628`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/711cb4e628f3277afc693230069ded6816aecd8b) · Keep Player Menu class artwork clear of world text
- [`8e4fdae56a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8e4fdae56afdb5aada0c91e9e60d726f5f20d947) · Add files via upload
- [`bf2fcf07ca`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bf2fcf07ca846328c1c856dc009e8dfc2c780b1e) · Replace masterclass cutouts with corrected artwork
- [`241b89e4e0`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/241b89e4e0fc5bcbc9c0a3086ddab468f08767f2) · Add clipboard paste to account import
- [`bd5e03e0e7`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/bd5e03e0e79f7de3398bdd2b8dbbb5716914f30e) · Improve mobile save import and add Toolbox shortcut
- [`07a6dbaef5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/07a6dbaef503334ce744a8de09a097c20f9f948f) · Add copy JSON data to Player Menu settings
- [`23cb018893`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/23cb0188930cfb14ca1dffd52492d2764ec699fd) · Fix Player Menu JavaScript syntax error
- [`5a8d380faa`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5a8d380faa0e958953cf48f7b1a3a54c060b8dec) · Format copied JSON across multiple lines
- [`5e7652f134`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5e7652f1343445bd20b8c7c5e1ee4569afe73574) · Improve full JSON clipboard copying on mobile
- [`997c8f26df`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/997c8f26df5ea7f3cdc7e727c7132bc3b845eb62) · JSON data 2
- [`95c8daea96`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/95c8daea96f8ced37982222e6ccd820b57b599eb) · Add full JSON file download option
- [`f96f2b8030`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f96f2b803037abad2fe237963a2d5f632532f35c) · Delete My-JSON-Data2.json
- [`3b83dd2264`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/3b83dd2264dc1bbfb47259c7b340705318bafd8d) · Add files via upload
- [`8b79a7a34c`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/8b79a7a34cf827e21d933b58fbce34ce6219b110) · Add JSON interpretation research guide
- [`f9707fa9e1`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f9707fa9e13a01b209e233b98646d0f9dbd05023) · Use imported character names and support wrapped JSON
- [`19d7fa2b0a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/19d7fa2b0a52907a5a30c87cdc32b98c358af260) · Remove obsolete custom-name styling
- [`a1d39834de`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/a1d39834de3837d934134795370422ed2889a439) · Document optional Vivaldi local transfer
- [`18821dcb1b`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/18821dcb1b740e3d56237259ed6bf820e3235e48) · Clarify Vivaldi Android extension setup
- [`ad617ce060`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/ad617ce0601777837760e031ba22188dd7851cbf) · Add separate guided JSON retrieval page
- [`59e03e8ead`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/59e03e8ead6a4d5f3085bccd59ebb17b838b3098) · Add global semi-automatic confirmation countdown
- [`5932fbfa52`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/5932fbfa524616f519ace6bfb0092889ac82c9ca) · Cover account import and Records changes in confirmation gate
- [`6797173f45`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6797173f45c558be521395ebf22348990959035d) · Clarify Records dataset rename confirmation
- [`d956369b95`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d956369b9532465dca7d84c12414229197443993) · Add initial JSON breakdown page to Player Menu
- [`d6b0eac071`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/d6b0eac0711a5ae9e7898a631dbee600c8ec0399) · Add per-character skill breakdown to JSON overview
- [`2a670ce8b6`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/2a670ce8b6b4aa1d44126402d1340a2ab9868832) · Include skill data keys when detecting character indices
- [`6122454fba`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6122454fba25d12f66898c95788ccd775f6a90a8) · Make JSON breakdown collapsible with exact JSON views
- [`e3677c77d2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e3677c77d21f5a904739691b875dcef667f35583) · Fix exact JSON views for nested account data
- [`65c667c78a`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/65c667c78ab41aaaee6d5293c6d44037aacf94ff) · Add verified achievements to JSON breakdown
- [`6de323fef4`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/6de323fef4a6f30156321b2e77e12bc6a9c06648) · Add Task Board to JSON breakdown
- [`f9330a2aee`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/f9330a2aeeb4e8b743443ad3a53ae39626b7b601) · Fix daily task rotation display
- [`50661575c2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/50661575c2cf59a3d86def22622ea7d32aafbb3c) · Add per-character quest breakdown to JSON view
- [`e9c90ff68d`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/e9c90ff68d580b11e85a45395f67bceb64cb9e98) · Fix quest JSON field matching
- [`b42e995e62`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/b42e995e62204f62d28b66f727577c5e26425eeb) · Correct Fishpaste quest key mapping
- [`7dc37aaca8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/7dc37aaca875e66bd2517e4e133d975a52075939) · Format complete quest JSON as nested objects
### Logbook register creation

- [`807ca295f5`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/807ca295f5251b4ecfe96286b34fa7f119ad7cd7) · Create the complete testing-branch commit history register (the preceding 479 commits are indexed above; this entry records the register-creation commit without duplicating any indexed SHA).

## 2027-01-03 · Character Page: initial UI build

### Scope
Started the dedicated Character Page flow from the Player Menu character cards.

### Implemented
- Character cards are keyboard-accessible and open a dedicated Character Page.
- The Player Menu toolbar remains visible while viewing a character.
- Added a character header with the selected character's name, class cutout, world, map, and AFK activity.
- Added the character block navigation with the initial **Basic Stats** section.
- Added responsive combat-stat and attribute tile layouts.
- Added restrained entrance, hover, and panel transitions, with reduced-motion preferences respected.
- Added a return-to-characters action.
- Opening the JSON breakdown while on a Character Page now closes the character view cleanly.

### Data and accuracy status
- The Basic Stats layout is present, but stat values are **not yet connected**.
- No raw JSON field guesses or fabricated sample values were added.
- Damage is intended to display the exact minimum-to-maximum range as minimum~maximum; the verified source mapping and calculation still need to be integrated.
- Sprite research remains out of scope for this stage.

### Verification
- Re-fetched the updated index.html from JSON-extract-LITE-test.
- JavaScript syntax checks passed for the modified Player Menu and JSON breakdown scripts.
- Confirmed the Character Page markup, accessible card activation, back control, reduced-motion styling, and JSON-navigation handoff are present.
- No live-browser interaction test was performed.

### Commits
- [9a04f549d3](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/9a04f549d30cdb06d70c4295b765720bb16e2d83) · Add responsive character detail page and Basic Stats layout
- [613b49110d](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/613b49110da4c26b7615cfd1dbc30bd8c7596363) · Coordinate character page and JSON breakdown navigation

## 2027-01-03 · Character Basic Stats: first save-data parser connection

### Implemented
- Connected the Character Page to the currently imported `window.IDLEON_ACCOUNT` object.
- Added a defensive parser for per-character `PVStatList_<index>` and `Lv0_<index>` fields. It accepts already-parsed arrays and JSON-encoded array strings.
- Parsed STR, AGI, WIS, and LUK from the verified Personal Values StatList positions 0–3.
- Parsed the character level from `Lv0_<index>[0]`.
- Added number formatting and clear unavailable states when source arrays or values are missing.
- Added a source-credit link to Morta1/IdleonToolbox for the raw field mapping.

### Important scope boundary
- This is the first parser connection, **not completion of the full Basic Stats engine**.
- Damage, HP, MP, Defence, Accuracy, Weapon Power, Critical Chance, Critical Damage, and Movement Speed are derived calculations. The inspected Morta1 implementation calculates these from extensive character and account-wide systems; the final values are not directly present in the sample raw save fields inspected.
- Those combat tiles therefore remain explicitly marked as requiring the calculation engine. No fake values or guessed field names are used.
- Damage must ultimately use the parser's exact minimum and maximum values, formatted with the tilde separator. The formula engine has not yet been ported.

### Verification
- JavaScript syntax check passed for the modified Player Menu script.
- Tested the parser against Morta1/IdleonToolbox's public fresh-save fixture: character 0 parsed STR 3740, AGI 7489, WIS 3089, LUK 3338, and level 478 from the expected arrays.
- Missing/malformed values return unavailable values rather than throwing or displaying fabricated numbers.
- No live-browser interaction test was performed.

### Source
- Morta1/IdleonToolbox character field parsing: `parsers/character.ts`
- Morta1/IdleonToolbox character stat display and mapping: `components/characters/statFacts.jsx`
- Morta1/IdleonToolbox damage and derived-stat calculation: `parsers/damage.ts`

### Commits
- [`fc5a9e3debd2`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/fc5a9e3debd2aac34b46aad47e400c225c15abcd) · Parse character attributes and connect Basic Stats to imported save
- [`424916a53cc8`](https://github.com/Cobi987/Afk-Engine-Calculator-/commit/424916a53cc8493efbb0273c5ea2e9019f64e326) · Credit character stat field mapping source
