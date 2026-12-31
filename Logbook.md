# AFK Engine Calculator Change Log

## 2026-12-31: Fresh Records line graph implementation

This log begins with the new graph implementation. It intentionally excludes all repository changes and project work completed before this entry.

### Records progress graph
- Added a fresh line graph to each Records dataset, independent of the previously removed chart implementation.
- The horizontal axis represents chronological snapshot order.
- Each metric is normalized independently against its first recorded value in that dataset. Its first value is indexed to 100.
- Available metric series are Resource/hr, Skill EXP/hr, Class EXP/hr, Kills/hr, and Coins/hr. A series is offered only when the dataset contains that metric.
- Resource labels are retained from the saved record (for example, ores/hr, catches/hr, or logs/hr).
- Skill EXP is read from Exp Converter snapshots. Class EXP is read from the Class EXP field or the other calculator EXP values, so Exp Converter Skill EXP is not misclassified as Class EXP.
- Each metric has a distinct line color. Point status colors are independent: blue for the first/baseline point, green when above that metric's first-ever value, red when below it, and grey when equal to it.
- Point status is compared with the metric's first-ever recorded value in the dataset, never the preceding snapshot.
- Smart Expand uses the highest and lowest currently visible indexed values and adds proportional padding. Hidden metrics are excluded from the vertical scale.
- A single-snapshot series is drawn flat at the 100 baseline.
- Gridlines can be toggled independently by axis. The 100 baseline is shown distinctly whenever it falls within the vertical range.
- The legend shows metric sprites, names, line colors, individual visibility toggles, and Show All / Hide All controls.
- Hiding every metric displays an explanatory empty state. Hidden metrics and saved measurements remain intact.

### Snapshot inspection
- Added a dedicated details panel below each graph.
- Desktop pointer hover and click, plus mobile tap and touch-swipe inspection, update the selected snapshot details.
- The selected snapshot is visually highlighted. Clicking the selected point again deselects it.
- The unselected panel displays: “Select a point to inspect snapshot details.”
- Snapshot details show the snapshot order, timestamp, metric sprites, metric names, and exact saved values.
- Multiple metrics from one snapshot are displayed together in the details panel.

### Graph navigation and zoom
- Added horizontal zoom controls, mouse-wheel zoom, mobile pinch zoom, and Reset H.
- Added vertical zoom controls and Reset V. Vertical zoom is separate from Smart Expand.
- Added Go to Latest, which scrolls to the newest snapshot without changing zoom.
- The graph begins at the available width and grows horizontally with snapshot history; horizontal scrolling becomes available as the timeline outgrows the viewport.
- Added optional Auto Scroll and Follow Graph settings. Both default to OFF and can be enabled independently.
- Added Compact Mode and Fullscreen Mode. The legend and Y-axis labels remain visible in Compact Mode.

### Animation
- New snapshot segments propagate from the preceding recorded point using a gentle easing curve.
- The newly added point fades in as the line reaches it.
- Existing points remain visible and stationary during the new-segment animation.
- Reduced-motion preferences disable the line and marker entrance animations.

### Preferences and persistence
- Added persistent graph preferences in a separate localStorage key named afkRecordsGraphPrefs_v1.
- Metric visibility, Auto Scroll, Follow Graph, horizontal and vertical zoom, gridline toggles, crosshair, and Compact Mode are retained across dataset switches and page reloads.
- Added Reset Preferences with a confirmation prompt. It restores graph defaults without deleting snapshots or changing measurements.
- Defaults: all available metrics visible; Auto Scroll OFF; Follow Graph OFF; horizontal and vertical zoom at 1×; both gridline directions ON; crosshair ON; Compact Mode OFF.

### Sprite choices
- Class EXP/hr uses the yellow XP sprite: https://idleontoolbox.com/data/XP.png
- Skill EXP/hr uses the rainbow XP sprite: https://idleontoolbox.com/data/XPskill.png
- Coins/hr uses the Dementia coin sprite: https://idleontoolbox.com/data/Coins5.png
- Resource/hr uses a generic resource sprite selected from the saved calculator type (Mining, Fishing, or Choppin').
- Kills/hr currently uses a skull glyph fallback because the exact base AFK kill-count skull asset was not available among the repository's verified assets during this implementation. The intended asset remains the 0-kill Multikill skull; Death Note skull sprites were deliberately not substituted.

### Data integrity and scope
- Existing Records snapshot storage, snapshot creation/deletion, dataset management, summary comparisons, filters, tables, export/import, and baseline classification were left in place.
- The graph is a presentation layer over existing saved snapshots. It does not rewrite, normalize, or mutate stored measurements.
- Graph preferences are separate from the Records dataset backup format.
- This implementation targets only calculator-v0.0.1-revision. The main branch was not changed.

### Verification status
- GitHub accepted the graph implementation commit.
- Automated syntax and runtime checks are still required after fetching the committed file.
- No claim is made that the live browser UI or deployed site has been tested.

### Implementation refinements
- Corrected a JavaScript quoting issue in the Kills/hr fallback marker and verified that all five inline JavaScript blocks parse successfully.
- Follow Graph now eases the horizontal viewport along with the new line segment; Auto Scroll remains a separate smooth jump toward the newest end after a snapshot is added.
- Dataset re-renders preserve the current horizontal scroll position when Auto Scroll and Follow Graph are both OFF.


### Records controller integration and validation
- Connected the graph module to the Records controller's private dataset and renderer scope through a small bridge, so graph insertion runs after the existing Records UI is rendered.
- Re-ran syntax validation after the integration change: all five inline JavaScript blocks parse successfully.
- Browser interaction testing and deployed-site verification have not yet been performed.


### Kills/hr sprite correction
- Checked the earlier Records graph implementation in commit `216140335e75652f21b81ee2e9b2532006660378` and restored its exact Kills/hr sprite: https://idleon.guide/wp-content/uploads/Death-Note-Skull-1.png.webp
- The new graph now uses the same Death Note Skull 1 image used by the previous graph, instead of the temporary skull glyph fallback.

### Records graph data-series integrity correction
- Fixed a metric-classification defect that could treat a generic `exp` field as Class EXP for incompatible calculator records and then connect those values in one apparent series.
- Skill EXP is now restricted to Exp Converter snapshots and reads only their `exp` measurement. Exp Converter Class EXP reads only its explicit `classExp` field. Other calculator snapshots use their explicit `classExp` field when present, otherwise their calculator-specific `exp` field as Class EXP.
- Split each metric into separate graph series by talent identity and calculator identity. Resource series are additionally separated by resource label. A line can no longer jump from one calculator/talent data type into another merely because both snapshots contain a field with the same name.
- Each compatible series now establishes its own first-valid-snapshot baseline. The baseline is not shared across different calculator/talent series.
- Within a compatible series, snapshots with a missing or invalid value now break the line into separate segments. The graph no longer removes missing points and bridges across them.
- Actual saved values remain the plotted points. No synthetic intermediate values or smoothing were added, so real spikes, dips, fluctuations, and plateaus remain visible.
- Updated legend visibility preferences to target each distinct metric series independently.
- Verification after this correction: all five non-empty inline JavaScript blocks passed syntax parsing. Browser interaction testing and live deployment verification have not been performed.

### Records dataset text-contrast correction
- Removed the document-wide `button, button * { color: #000 !important }` rule, which forced black text across all buttons and button contents, including controls inside the dark Records datasets.
- Replaced it with a Records-dataset-scoped readable text rule using the site's light text variable. This restores contrast for dataset controls without imposing black text on unrelated buttons throughout the site.

### Records graph metric, contrast, horizontal scrolling, and history playback correction
- Corrected graph metric mapping so every finite `rec.exp` value is Skill EXP/hr and uses the rainbow Skill EXP sprite (`https://idleontoolbox.com/data/XPskill.png`). Class EXP/hr now uses only the distinct `rec.classExp` field; generic EXP values from talent calculators are no longer misclassified as Class EXP.
- Standardized resource metric presentation to `Resource/hr` rather than calculator-specific labels such as `ores/hr`. Updated the dataset table heading, first-versus-latest summary, post-baseline details, and graph legend/detail labels accordingly. Updated the dataset EXP column heading to `Skill EXP/hr`.
- Strengthened readable text contrast for dataset table headers, values, differences, and classification labels, while retaining readable dataset action-button text.
- Made the graph's SVG host expand to its full content width, exposed a horizontal scrollbar, and allowed horizontal touch panning. Removed the wheel handler that intercepted normal scrolling and converted every wheel gesture into horizontal zoom; the H+/H− controls remain available for zooming.
- Added a `Play History` control. It progressively reveals the historical graph from the earliest snapshot to the latest, follows the revealed portion horizontally, updates the selected snapshot details during playback, and supports pause, resume, and replay. Playback is stopped safely if graph settings cause a rerender. The SVG reveal clip uses user-space coordinates.
- No snapshot data was deleted or rewritten. Existing stored resource labels are normalized at display time.
- Verification: JavaScript syntax parsing and targeted source checks are recorded separately after the implementation. Browser interaction and visual testing are not claimed unless performed.
- History playback is disabled when the dataset has no snapshots or no visible graphable metric series.

### Shared graph baseline origin alignment
- Changed Records graph series construction so every metric line begins at the exact same chart origin: the first snapshot's x-coordinate at the normalized baseline of 100.
- Each metric still uses its own first valid recorded value as its normalization reference. When that metric's first valid observation occurs later in the dataset, the line begins at the shared origin and connects horizontally along 100 to the actual first-observation position. The recorded point remains at its real snapshot index; no snapshot data or timestamps are shifted.
- The synthetic shared-origin anchor is used for line geometry only and is not added as a selectable snapshot marker or as an extra data record.
- Verification: all five non-empty inline JavaScript blocks passed syntax parsing after this change. Browser rendering has not yet been visually tested.

### Power Strike graph baseline correction
- Power Strike metric series now preferentially normalize against the saved unequipped PS0 snapshot: raw invested points (inv) equal to 0 and hotbarEquipped explicitly false.
- This prevents a later/higher-level Power Strike snapshot from becoming the normalization baseline when the unequipped PS0 reference is present in the same dataset and series. Other calculator/talent series retain their first-valid-snapshot baseline behavior.
- The synthetic baseline geometry anchor is now inserted before chronological real points. This keeps line geometry correctly ordered even when the chosen PS0 reference is not the earliest timestamp; actual snapshots remain at their recorded positions and are the only selectable points.
- If an unequipped PS0 snapshot is absent from that dataset/series, the graph safely falls back to its existing first-valid-snapshot baseline. No measurement is fabricated or inserted.
- The user's recorded PS0 reference is 447,883 Kills/hr and 1,130,441 Class EXP/hr; the PS160 comparison is 762,727 Kills/hr and 1,925,099 Class EXP/hr (approximately +70.3% for both). These are reference observations, not hard-coded graph data.

### Power Strike zero-level input validation fix
- Updated the shared Power Strike whole-number input parser to accept zero as a valid non-negative whole number, including the V.0.2 invested Power Strike level input.
- Kept the rational parser's default behavior strict: reference Kills/hr, Class EXP/hr, coin/rate readings still reject zero unless a caller explicitly opts into zero. This avoids accidentally treating empty/zero measurements as valid positive baselines.


### Records graph null-gap and Y-axis clipping correction
- Made each metric series retain a snapshot-aligned values array. Snapshots that do not belong to that calculator/talent series, or that lack a finite measurement, are represented as `null`, never as zero.
- Kept line construction segmented at null entries and explicitly marked each series with `spanGaps: false`; missing snapshots therefore cannot be bridged by a line or rendered as a false zero-value ramp.
- Clamped the graph's lower Y-axis bound to zero after vertical zoom calculations, preventing negative values and gridlines from appearing below zero.
- Increased the chart's left plotting margin from 72px to 104px so Y-axis tick labels have additional room on narrow mobile viewports. Updated the history-playback viewport calculation to use the same plotting margin.
- Preserved the existing graph layout and dynamic snapshot selection cards; no snapshot-selection card markup or layout was changed.
- Verification: pending syntax checks and source review. Browser visual testing and deployed-site verification have not been performed.


### Records graph Y-axis baseline and left-padding refinement
- Made the custom SVG Y-axis lower bound explicit as `yMin` and enforce `yMin = Math.max(0, yMin)` after vertical zoom range calculation. The lower axis/gridline therefore cannot fall below zero.
- Increased the chart left plot offset from 104px to 124px, an additional 20px, and updated history playback's matching plot offset.
- Kept all Y-axis tick labels right-aligned with `text-anchor="end"`, so full tick values extend leftward from their anchor within the increased margin.
- No graph layout structure or dynamic snapshot selection card markup was changed.
- Verification: pending syntax checks and source review. Browser visual testing and deployed-site verification have not been performed.


### Blunder Hills mob Library cleanup and secret slayer badges
- Rewrote the General Info text for all ten current Blunder Hills mobs to be brief and explicitly identify each mob's Card drop. Removed the previous “associated with” phrasing from each mob's description and practical summary.
- Updated each mob's Library General Info entry to identify its Blunder Hills location and corresponding Card drop. Existing Card drop records and their ten verified sprite URLs remain unchanged.
- Added one persistent global mob-kill counter shared by the Carousel and Library sprite interactions. Each successful mob click increments the same counter.
- Added three one-time secret badge unlocks at 10, 50, and 100 total mob kills: Secret Slayer I, Secret Slayer II, and Secret Slayer III. Progress and awarded tiers persist in local storage.
- Updated click-to-kill animation handling to strip the GIF's Netscape looping extension, allowing one play-through. The completed death pose remains visible for 1.5 seconds, fades out over 0.75 seconds, then the static mob sprite returns with a 1-second fade-in.
- Verification: all five non-empty inline JavaScript blocks passed syntax parsing. Source checks confirmed all ten mob descriptions and practical summaries meet the brief format, and the badge thresholds and animation timing are present. Browser interaction and visual timing have not yet been tested.


### Blunder Hills mob General Info base-drop restoration
- Restored the complete set of recorded MAIN/Base Drop items to the General Info descriptions and practical summaries for all ten current Blunder Hills mobs.
- Kept each mob's separate Card drop reference intact. Card entries and the shared Coins entry are not duplicated in the Main base drops list.
- Included shared base drops under every applicable source mob, including Special Talent Book: Bored To Death Lv 100 for Slime and Baby Boa, and Hot Dog for Gigafrog and Wode Board.
- No drop-table classifications, drop records, sprite URLs, or mob-kill behavior were changed.
- Verification: source assertions checked all ten restored drop lists and their separate Card drop references. Browser rendering and deployed-site behavior have not been tested.


### Global Library General Info reference formatting
- Standardized inline references throughout Library General Info so referenced entries display their own Library sprite beside a color-coded hyperlink to the intended Library entry. Sprite images are presentation elements and are not clickable; the adjacent text link performs navigation.
- Removed raw, manually embedded sprite-image URLs from General Info descriptions and routed those references through the shared Library reference renderer.
- Added dedicated inline sprite-and-link rendering for Branch A and Branch B formula references.
- Updated Blunder Hills mob General Info to use each mob's complete description, so every listed Main base drop and Card drop is linked to its corresponding Library entry.
- Applied a red link color to Red Frisbee to match its name. Existing item sprite assets remain sourced from their Library entries.
- Verification: all 5 non-empty inline JavaScript blocks passed syntax parsing; all 14 raw inline image tags were removed from the General Info map. Browser visual testing and deployed-site verification have not been performed.


### Pixel Game primary font test (temporary)
- Added both Pixel Game OpenType files to the `fonts/` directory, preserving their original blob contents.
- Temporarily configured `Pixel Game.otf` as the primary site font through `@font-face`, retaining the existing 700-weight typography and system font fallbacks.
- `Pixel Game Extrude.otf` remains available for comparison but is not applied.
- This is a reversible visual test, not a permanent font adoption. Browser rendering and deployed-site verification have not been performed.


### Pixel Game primary font test rollback
- Reverted the temporary primary-font test after the user reported that the rendered font still appeared unchanged.
- Removed the Pixel Game `@font-face` declaration and restored all 29 primary font stacks to the original system-font stack.
- Kept `fonts/Pixel Game.otf` and `fonts/Pixel Game Extrude.otf` in the `fonts/` directory; no font files were changed or removed.
- Browser rendering and deployed-site behavior remain unverified.


### Pixel Game Extrude primary font test (temporary)
- Applied `Pixel Game Extrude.otf` as the primary site font through an `@font-face` declaration pointing to `fonts/Pixel%20Game%20Extrude.otf`.
- Replaced all 29 primary system-font stacks with `Pixel Game Extrude` followed by the existing system-font fallbacks.
- This is a separate temporary test after the regular Pixel Game font test appeared unchanged; the regular font test was already reverted.
- Both font files remain in the `fonts/` directory. No other typography declarations were intentionally changed.
- CSS and repository file references were checked; browser rendering and deployed-site behavior have not been independently verified.


### Pixel Game Extrude font override correction
- Investigated why the temporary font test appeared unchanged and found a later global CSS rule forcing nearly all elements to Arial with `!important`, plus higher-priority Ode to Idle Gaming overrides for headings and buttons.
- Updated those conflicting rules to prioritize `Pixel Game Extrude` while retaining Arial/Helvetica fallbacks and the existing bold weight.
- Kept the existing `@font-face` declaration and font asset path `fonts/Pixel%20Game%20Extrude.otf`.
- This correction is intended to make the selected font apply across normal text as well as the previously targeted UI elements. Browser rendering and deployed-site behavior have not yet been independently verified.


### Pixel Game Extrude font test rollback
- Reverted the Pixel Game Extrude typography test after the user reported that the font rendered but made the text unreadable/nonsensical.
- Removed its `@font-face` declaration and restored the original system-font stacks, global Arial override, and Ode to Idle Gaming overrides.
- Kept both font files in `fonts/` for possible later inspection; no font assets were deleted or modified.
- The test indicates the font can be applied by the browser, but its glyph mapping/character support is unsuitable for the site's text as currently rendered. No further diagnosis of the font file has been performed.

### Pixel Operator font loading correction
- **Font asset declaration — `index.html`, lines 360-366:** contains the embedded Pixel Operator TrueType font and its `@font-face` declaration.
- **Root cause — `index.html`, line 362:** the Base64 font data had been split across many physical lines inside an unquoted CSS `url()`. The browser could reject that malformed URL and fall back to its default sans-serif font, which appeared as Arial.
- **Font URL correction — `index.html`, line 362:** removed all whitespace from the Base64 payload and enclosed the complete data URL in quotes. The embedded font bytes were preserved; only the CSS URL formatting changed.
- **Earlier font rules — `index.html`, lines 308-318 and line 562:** these define the existing Ode to Idle Gaming and Arial typography rules. The final Pixel Operator rule takes precedence over them.
- **Earlier Pixel Operator rule — `index.html`, lines 367-371:** retains the earlier head-level font declaration. It is not relied upon as the final override.
- **Final Pixel Operator override — `index.html`, lines 6146-6152:** applies Pixel Operator after the page's other styles.
- **Verification:** checked the embedded font's TrueType signature and internal family name (Pixel Operator), confirmed the Base64 payload is now a single-line quoted CSS URL, and checked the final override's location. Actual browser rendering and deployed-site behavior have not yet been independently verified.

### Mob Base Drops cleanup: exclude quest-only items
- Removed six quest-only items from the ten Blunder Hills mobs' Base Drops data: Red Frisbee, Strange Rock, Corporatube Sub, Employment Statistics, Instablab Follower, and Wood Board Bone. These are quest materials/items rather than useful AFK Engine drop information.
- **Mob General Info descriptions and practical summaries — `index.html`, lines 1955-1956, 2044-2045, 2100-2101, 2129-2130, and 2158-2159:** removed the corresponding quest-only items from Wood Mushroom, Baby Boa, Poop, Rat, and Wode Board. Each mob's Card drop reference remains intact.
- **Base Drops Library group — `index.html`, line 4153:** removed the six matching item IDs from the Base Drops group membership.
- **Mob drop tables — `index.html`, line 4567:** removed the six items from their mobs' Base Drops rows. Rare-drop groups, AFK-relevant drops, Coins, and the separate Library records for these items were left unchanged.
- **Verification:** parsed the updated mob drop-table data and confirmed none of the six items remain in any mob's Base Drops group. Checked the Base Drops group membership and all ten mob descriptions/practical summaries. No JavaScript logic was changed. Browser interaction and deployed-site behavior have not been tested.
