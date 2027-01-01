# Sprite Classification Registry

## Sprite finding method

Use this workflow whenever searching for a new sprite:

1. Go to any source **except Idleon Wiki**.
2. Search for the specified sprite.
3. Preview the candidate image(s).
4. Open the image in an external browser.
5. Share the image and copy its link.
6. Paste all collected links here for review.

Prefer the direct image/asset link, not just the webpage containing it. Do not treat a candidate as verified until the image has been previewed and its link checked. Record the source URL and verification status in this registry.


**Repository:** `Cobi987/Afk-Engine-Calculator-`  
**Branch:** `JSON-extract-LITE-test`  
**Registry baseline:** copied from `calculator-v0.0.1-revision`  
**Testing-branch source inspected:** `index.html` at blob `2728f12aa34687656b2b80d7ae2a5065ca51aa79`  
**Purpose:** Inventory of image sprites currently referenced by the live-site branch. This is a reference document, not a runtime asset manifest.

## Scope and counting

- Includes unique external image URLs found in the current `index.html` source: home page, Library, classification labels, mob collection, drop tables, and inline references.
- Duplicate uses of the same URL are listed once.
- Also records two embedded base64 category sprites used by the drop-table UI.
- Does not catalogue every Idleon sprite in the game.
- Research-only coin candidates are excluded unless already referenced by the website.
- A URL in source confirms it is referenced by the website, not that its remote image was independently revalidated in a browser.

**External image inventory:** 159 unique URL references (117 Idleon Toolbox `/data/` assets, 41 mob image/animation URLs, 1 background URL).

## Sprite names cross-reference

Names below were matched against the testing-branch `index.html` labels/data and Morta1 / IdleonToolbox extracted data where available. GIFs are labelled by both mob and animation state. Where the source did not establish an exact in-game name, the entry is explicitly marked unresolved rather than guessed.

### Mob sprites and animation states
- **Crystal Carrot — death animation** — [death.gif](https://idleontoolbox.com/monsters/Crystal0/death.gif)
- **Crystal Carrot — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/Crystal0/idle.gif)
- **Crystal Carrot — Static image** — [static.png](https://idleontoolbox.com/monsters/Crystal0/static.png)
- **Crystal Carrot — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/Crystal0/walk.gif)
- **Carrotman — death animation** — [death.gif](https://idleontoolbox.com/monsters/carrotO/death.gif)
- **Carrotman — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/carrotO/idle.gif)
- **Carrotman — Static image** — [static.png](https://idleontoolbox.com/monsters/carrotO/static.png)
- **Carrotman — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/carrotO/walk.gif)
- **Gigafrog — death animation** — [death.gif](https://idleontoolbox.com/monsters/frogBIG/death.gif)
- **Gigafrog — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/frogBIG/idle.gif)
- **Gigafrog — Static image** — [static.png](https://idleontoolbox.com/monsters/frogBIG/static.png)
- **Gigafrog — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/frogBIG/walk.gif)
- **Glublin — death animation** — [death.gif](https://idleontoolbox.com/monsters/goblinG/death.gif)
- **Glublin — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/goblinG/idle.gif)
- **Glublin — Static image** — [static.png](https://idleontoolbox.com/monsters/goblinG/static.png)
- **Glublin — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/goblinG/walk.gif)
- **Green Mushroom — Static image** — [static.png](https://idleontoolbox.com/monsters/mushG/static.png)
- **Red Mushroom — death animation** — [death.gif](https://idleontoolbox.com/monsters/mushW/death.gif)
- **Red Mushroom — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/mushW/idle.gif)
- **Red Mushroom — Static image** — [static.png](https://idleontoolbox.com/monsters/mushW/static.png)
- **Red Mushroom — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/mushW/walk.gif)
- **Wode Board — death animation** — [death.gif](https://idleontoolbox.com/monsters/plank/death.gif)
- **Wode Board — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/plank/idle.gif)
- **Wode Board — Static image** — [static.png](https://idleontoolbox.com/monsters/plank/static.png)
- **Wode Board — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/plank/walk.gif)
- **Poop — death animation** — [death.gif](https://idleontoolbox.com/monsters/poopSmall/death.gif)
- **Poop — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/poopSmall/idle.gif)
- **Poop — Static image** — [static.png](https://idleontoolbox.com/monsters/poopSmall/static.png)
- **Poop — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/poopSmall/walk.gif)
- **Rat — death animation** — [death.gif](https://idleontoolbox.com/monsters/ratB/death.gif)
- **Rat — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/ratB/idle.gif)
- **Rat — Static image** — [static.png](https://idleontoolbox.com/monsters/ratB/static.png)
- **Rat — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/ratB/walk.gif)
- **Green Slime — death animation** — [death.gif](https://idleontoolbox.com/monsters/slimeG/death.gif)
- **Green Slime — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/slimeG/idle.gif)
- **Green Slime — Static image** — [static.png](https://idleontoolbox.com/monsters/slimeG/static.png)
- **Green Slime — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/slimeG/walk.gif)
- **Green Snake — death animation** — [death.gif](https://idleontoolbox.com/monsters/snakeG/death.gif)
- **Green Snake — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/snakeG/idle.gif)
- **Green Snake — Static image** — [static.png](https://idleontoolbox.com/monsters/snakeG/static.png)
- **Green Snake — walk animation** — [walk.gif](https://idleontoolbox.com/monsters/snakeG/walk.gif)
- **Glunko Supreme — idle animation** — [idle.gif](https://idleontoolbox.com/monsters/slimeBz/idle.gif)
- **Glunko Supreme — Static image** — [static.png](https://idleontoolbox.com/monsters/slimeBz/static.png)

### Idleon Toolbox `/data/` sprites
- **Green Mushroom Card** — [CardsA0.png](https://idleontoolbox.com/data/CardsA0.png)
- **Dementia Coin** — [Coins5.png](https://idleontoolbox.com/data/Coins5.png)
- **Copper Coin** — [Coins1.png](https://idleontoolbox.com/data/Coins1.png)
- **Silver Coin** — [Coins2.png](https://idleontoolbox.com/data/Coins2.png)
- **Gold Coin** — [Coins3.png](https://idleontoolbox.com/data/Coins3.png)
- **Platinum Coin** — [Coins4.png](https://idleontoolbox.com/data/Coins4.png)
- **Void Coin** — [Coins6.png](https://idleontoolbox.com/data/Coins6.png)
- **Lustre Coin** — [Coins7.png](https://idleontoolbox.com/data/Coins7.png)
- **Starfire Coin** — [Coins8.png](https://idleontoolbox.com/data/Coins8.png)
- **Dreadlo Coin** — [Coins9.png](https://idleontoolbox.com/data/Coins9.png)
- **Godshard Coin** — [Coins10.png](https://idleontoolbox.com/data/Coins10.png)
- **Sunder Coin** — [Coins11.png](https://idleontoolbox.com/data/Coins11.png)
- **Tydal Coin** — [Coins12.png](https://idleontoolbox.com/data/Coins12.png)
- **Marbiglass Coin** — [Coins13.png](https://idleontoolbox.com/data/Coins13.png)
- **Orberal Coin** — [Coins14.png](https://idleontoolbox.com/data/Coins14.png)
- **Eclipse Coin** — [Coins15.png](https://idleontoolbox.com/data/Coins15.png)
- **Laboratory Chip category icon** — [ConsoleChip0.png](https://idleontoolbox.com/data/ConsoleChip0.png)
- **Copper Ore (Mining skill icon)** — [Copper.png](https://idleontoolbox.com/data/Copper.png)
- **Fur Shirt (recipe/drop sprite)** — [EquipmentShirts10.png](https://idleontoolbox.com/data/EquipmentShirts10.png)
- **Power Statue** — [EquipmentStatues1.png](https://idleontoolbox.com/data/EquipmentStatues1.png)
- **Fishing skill icon** — [Fish1.png](https://idleontoolbox.com/data/Fish1.png)
- **Oak Tree (Choppin skill icon)** — [OakTree.png](https://idleontoolbox.com/data/OakTree.png)
- **Premium Gem / gem-shop icon** — [PremiumGem.png](https://idleontoolbox.com/data/PremiumGem.png)
- **Fur Shirt recipe icon** — [SmithingRecipes1.png](https://idleontoolbox.com/data/SmithingRecipes1.png)
- **Special Talent Book (shared icon for several special talent books)** — [TalentBook1.png](https://idleontoolbox.com/data/TalentBook1.png)
- **Vials interface icon** — [aVials1.png](https://idleontoolbox.com/data/aVials1.png)
- **Poop Card** — [CardsA10.png](https://idleontoolbox.com/data/CardsA10.png)
- **Rat Card** — [CardsA11.png](https://idleontoolbox.com/data/CardsA11.png)
- **Crystal Carrot Card** — [CardsA14.png](https://idleontoolbox.com/data/CardsA14.png)
- **Wood Mushroom Card** — [CardsA16.png](https://idleontoolbox.com/data/CardsA16.png)
- **Slime Card** — [CardsA4.png](https://idleontoolbox.com/data/CardsA4.png)
- **Baby Boa Card** — [CardsA5.png](https://idleontoolbox.com/data/CardsA5.png)
- **Carrotman Card** — [CardsA6.png](https://idleontoolbox.com/data/CardsA6.png)
- **Glublin Card** — [CardsA7.png](https://idleontoolbox.com/data/CardsA7.png)
- **Wode Board Card** — [CardsA8.png](https://idleontoolbox.com/data/CardsA8.png)
- **Gigafrog Card** — [CardsA9.png](https://idleontoolbox.com/data/CardsA9.png)
- **Forest Fibre Card** — [CardsB1.png](https://idleontoolbox.com/data/CardsB1.png)
- **Thumb POW (Vial)** — [CardsC7.png](https://idleontoolbox.com/data/CardsC7.png)
- **Construction Tower icon (exact in-game label not independently resolved)** — [ConTower1.png](https://idleontoolbox.com/data/ConTower1.png)
- **Laboratory chip sprite (item name unresolved)** — [ConsoleChip20.png](https://idleontoolbox.com/data/ConsoleChip20.png)
- **Omega Nanochip** — [ConsoleChip21.png](https://idleontoolbox.com/data/ConsoleChip21.png)
- **My 1st Chemistry Set** — [CraftMat5.png](https://idleontoolbox.com/data/CraftMat5.png)
- **Carrot Launcher** — [EquipmentBows4.png](https://idleontoolbox.com/data/EquipmentBows4.png)
- **White Headband** — [EquipmentHats5.png](https://idleontoolbox.com/data/EquipmentHats5.png)
- **Give Up On Life Pants** — [EquipmentPants10.png](https://idleontoolbox.com/data/EquipmentPants10.png)
- **Bleached Designer Wode Patch Pants (recipe/drop sprite)** — [EquipmentPants15.png](https://idleontoolbox.com/data/EquipmentPants15.png)
- **Bandito Pantaloon (recipe/drop sprite)** — [EquipmentPants23.png](https://idleontoolbox.com/data/EquipmentPants23.png)
- **Charred Pendant (recipe/drop sprite)** — [EquipmentPendant34.png](https://idleontoolbox.com/data/EquipmentPendant34.png)
- **Dooble Goopi (recipe/drop sprite)** — [EquipmentRings14.png](https://idleontoolbox.com/data/EquipmentRings14.png)
- **Copper Band (recipe/drop sprite)** — [EquipmentRings2.png](https://idleontoolbox.com/data/EquipmentRings2.png)
- **Steel Band (recipe/drop sprite)** — [EquipmentRings3.png](https://idleontoolbox.com/data/EquipmentRings3.png)
- **Planktop** — [EquipmentShirts19.png](https://idleontoolbox.com/data/EquipmentShirts19.png)
- **Tattered Cloth** — [EquipmentShirts21.png](https://idleontoolbox.com/data/EquipmentShirts21.png)
- **Goo Galoshes (recipe/drop sprite)** — [EquipmentShoes7.png](https://idleontoolbox.com/data/EquipmentShoes7.png)
- **Beholder Statue** — [EquipmentStatues14.png](https://idleontoolbox.com/data/EquipmentStatues14.png)
- **Bullseye Statue** — [EquipmentStatues15.png](https://idleontoolbox.com/data/EquipmentStatues15.png)
- **Speed Statue** — [EquipmentStatues2.png](https://idleontoolbox.com/data/EquipmentStatues2.png)
- **Mining Statue** — [EquipmentStatues3.png](https://idleontoolbox.com/data/EquipmentStatues3.png)
- **Feasty Statue** — [EquipmentStatues4.png](https://idleontoolbox.com/data/EquipmentStatues4.png)
- **Health Statue** — [EquipmentStatues5.png](https://idleontoolbox.com/data/EquipmentStatues5.png)
- **Lumberbob Statue** — [EquipmentStatues7.png](https://idleontoolbox.com/data/EquipmentStatues7.png)
- **Golden Nomwich** — [FoodG4.png](https://idleontoolbox.com/data/FoodG4.png)
- **Cheezy Pizza** — [FoodHealth2.png](https://idleontoolbox.com/data/FoodHealth2.png)
- **Hot Dog** — [FoodHealth3.png](https://idleontoolbox.com/data/FoodHealth3.png)
- **Small Speed Potion** — [FoodPotGr1.png](https://idleontoolbox.com/data/FoodPotGr1.png)
- **Small Mana Potion** — [FoodPotMana1.png](https://idleontoolbox.com/data/FoodPotMana1.png)
- **Small Strength Potion** — [FoodPotOr1.png](https://idleontoolbox.com/data/FoodPotOr1.png)
- **Average Strength Potion** — [FoodPotOr2.png](https://idleontoolbox.com/data/FoodPotOr2.png)
- **Small Life Potion** — [FoodPotRe1.png](https://idleontoolbox.com/data/FoodPotRe1.png)
- **Average Life Potion** — [FoodPotRe2.png](https://idleontoolbox.com/data/FoodPotRe2.png)
- **Glublin Ear** — [Forest1.png](https://idleontoolbox.com/data/Forest1.png)
- **Plank** — [Forest2.png](https://idleontoolbox.com/data/Forest2.png)
- **Bullfrog Horn** — [Forest3.png](https://idleontoolbox.com/data/Forest3.png)
- **Snakeskinventory Bag** — [InvBag100.png](https://idleontoolbox.com/data/InvBag100.png)
- **Slime Sludge** — [Jungle1.png](https://idleontoolbox.com/data/Jungle1.png)
- **Snake Skin** — [Jungle2.png](https://idleontoolbox.com/data/Jungle2.png)
- **Carrot Cube** — [Jungle3.png](https://idleontoolbox.com/data/Jungle3.png)
- **Vial Mastery** — [LabBonus10.png](https://idleontoolbox.com/data/LabBonus10.png)
- **Grass Leaf** — [Leaf1.png](https://idleontoolbox.com/data/Leaf1.png)
- **Bronze Obol of Pop** — [ObolBronzePop.png](https://idleontoolbox.com/data/ObolBronzePop.png)
- **Toxic Sludge** — [OilBarrel2.png](https://idleontoolbox.com/data/OilBarrel2.png)
- **Quest-related sprite (exact item name unresolved)** — [Quest115.png](https://idleontoolbox.com/data/Quest115.png)
- **Planktop (quest/item sprite reference)** — [Quest12.png](https://idleontoolbox.com/data/Quest12.png)
- **Instablab Follower** — [Quest14.png](https://idleontoolbox.com/data/Quest14.png)
- **Woodular Circle** — [Quest15.png](https://idleontoolbox.com/data/Quest15.png)
- **Time Thingy** — [Quest21.png](https://idleontoolbox.com/data/Quest21.png)
- **Rats Tail** — [Quest22.png](https://idleontoolbox.com/data/Quest22.png)
- **Plank** — [Quest23.png](https://idleontoolbox.com/data/Quest23.png)
- **Cloudsound Follower** — [Quest24.png](https://idleontoolbox.com/data/Quest24.png)
- **Longsword Stamp** — [Quest7.png](https://idleontoolbox.com/data/Quest7.png)
- **Talent Point Reset Fragment** — [ResetFrag.png](https://idleontoolbox.com/data/ResetFrag.png)
- **Corn Kernels** — [Sewers1.png](https://idleontoolbox.com/data/Sewers1.png)
- **Golden Plop** — [Sewers1b.png](https://idleontoolbox.com/data/Sewers1b.png)
- **Rats Tail** — [Sewers2.png](https://idleontoolbox.com/data/Sewers2.png)
- **Silver Pen** — [SilverPen.png](https://idleontoolbox.com/data/SilverPen.png)
- **Smithing Hammer and Chisel (Anvil interface icon)** — [SmithingHammerChisel.png](https://idleontoolbox.com/data/SmithingHammerChisel.png)
- **Battleaxe Stamp** — [StampA10.png](https://idleontoolbox.com/data/StampA10.png)
- **Book Stamp** — [StampA13.png](https://idleontoolbox.com/data/StampA13.png)
- **Longsword Stamp** — [StampA7.png](https://idleontoolbox.com/data/StampA7.png)
- **Kapow Stamp** — [StampA8.png](https://idleontoolbox.com/data/StampA8.png)
- **High IQ Lumber Stamp** — [StampB11.png](https://idleontoolbox.com/data/StampB11.png)
- **Anvil Zoomer Stamp** — [StampB3.png](https://idleontoolbox.com/data/StampB3.png)
- **Smart Dirt Stamp** — [StampB9.png](https://idleontoolbox.com/data/StampB9.png)
- **Crystallin** — [StampC3.png](https://idleontoolbox.com/data/StampC3.png)
- **Armor Upgrade Stone I** — [StoneA1.png](https://idleontoolbox.com/data/StoneA1.png)
- **Helmet Upgrade Stone I** — [StoneHelm1.png](https://idleontoolbox.com/data/StoneHelm1.png)
- **Tool Upgrade Stone I** — [StoneT1.png](https://idleontoolbox.com/data/StoneT1.png)
- **Tool Upgrade Stone II** — [StoneT2.png](https://idleontoolbox.com/data/StoneT2.png)
- **Weapon Upgrade Stone I** — [StoneW1.png](https://idleontoolbox.com/data/StoneW1.png)
- **Mystery Upgrade Stone I** — [StoneZ1.png](https://idleontoolbox.com/data/StoneZ1.png)
- **Time Candy (tier 1)** — [Timecandy1.png](https://idleontoolbox.com/data/Timecandy1.png)
- **Time Candy (tier 2)** — [Timecandy2.png](https://idleontoolbox.com/data/Timecandy2.png)
- **Time Candy (tier 3)** — [Timecandy3.png](https://idleontoolbox.com/data/Timecandy3.png)
- **Time Candy (tier 4)** — [Timecandy4.png](https://idleontoolbox.com/data/Timecandy4.png)
- **Time Candy (tier 5)** — [Timecandy5.png](https://idleontoolbox.com/data/Timecandy5.png)
- **Time Candy (tier 6)** — [Timecandy6.png](https://idleontoolbox.com/data/Timecandy6.png)
- **Woodular Circle** — [TreeInterior1b.png](https://idleontoolbox.com/data/TreeInterior1b.png)
- **Lucky Lad** — [Trophy2.png](https://idleontoolbox.com/data/Trophy2.png)
- **Big Pick** — [UISkillIcon100.png](https://idleontoolbox.com/data/UISkillIcon100.png)
- **Worming Undercover** — [UISkillIcon115.png](https://idleontoolbox.com/data/UISkillIcon115.png)
- **Generic skill icon / fallback (specific talent not identified)** — [UISkillIcon12.png](https://idleontoolbox.com/data/UISkillIcon12.png)
- **Records interface icon** — [UISkillIcon32.png](https://idleontoolbox.com/data/UISkillIcon32.png)
- **Log On Logs** — [UISkillIcon460.png](https://idleontoolbox.com/data/UISkillIcon460.png)
- **Attacks on Simmer** — [UISkillIcon624.png](https://idleontoolbox.com/data/UISkillIcon624.png)
- **Convert Better, Darnit!** — [UISkillIcon626.png](https://idleontoolbox.com/data/UISkillIcon626.png)
- **Sandy Pot Card** — [UISkillIcon630.png](https://idleontoolbox.com/data/UISkillIcon630.png)
- **Power Strike** — [UISkillIcon90.png](https://idleontoolbox.com/data/UISkillIcon90.png)
- **Vault upgrade icon (upgrade identity unresolved)** — [VaultUpg4.png](https://idleontoolbox.com/data/VaultUpg4.png)
- **Pot of Gold Pack** — [VaultUpg42.png](https://idleontoolbox.com/data/VaultUpg42.png)
- **Omega Motherboard** — [bon_u.png](https://idleontoolbox.com/data/bon_u.png)
- **Bottled Town Teleport** — [rtt0.png](https://idleontoolbox.com/data/rtt0.png)
- **Skill EXP icon** — [XPskill.png](https://idleontoolbox.com/data/XPskill.png)
- **Class EXP icon** — [XP.png](https://idleontoolbox.com/data/XP.png)

### Other referenced image assets
- **Idleon game background image (exact scene name not established)** — [Background.png](https://idleon.wiki/images/2/26/Background.png)
- **Rift icon** — [Rift_6.png](https://idleontoolbox.com/etc/Rift_6.png)
- **Death Note skull icon** — [Death-Note-Skull-1.png](https://idleon.guide/wp-content/uploads/Death-Note-Skull-1.png)
- **Frozen landscape under a starry sky (landing-page background)** — [bg_2.png](https://idleontoolbox.com/etc/bg_2.png)

### Embedded category sprites
- **Rare Drops category icon** — `MOB_DROP_RARE_SPRITE` (embedded base64 image in `index.html`).
- **Super Rare Drops category icon** — `MOB_DROP_SUPER_RARE_SPRITE` (embedded base64 image in `index.html`).

### Naming notes
- The sprite filename is preserved alongside the readable label so the asset can be located without ambiguity.
- For mob GIFs, the action/state is part of the label: for example, **Crystal Carrot — Death animation**.
- Some files are category/UI icons or shared item icons, not individual collectible items. Those are named by their actual interface role.
- Entries marked **unresolved** still need a visual/source match before they can be assigned a more specific in-game name.
## 1. Site background

- [Background.png](https://idleon.wiki/images/2/26/Background.png)

## 2. Mob collection sprites and animations

Static images and animation assets currently referenced for the mob collection:

- [death.gif](https://idleontoolbox.com/monsters/Crystal0/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/Crystal0/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/Crystal0/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/Crystal0/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/carrotO/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/carrotO/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/carrotO/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/carrotO/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/frogBIG/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/frogBIG/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/frogBIG/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/frogBIG/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/goblinG/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/goblinG/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/goblinG/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/goblinG/walk.gif)
- [static.png](https://idleontoolbox.com/monsters/mushG/static.png)
- [death.gif](https://idleontoolbox.com/monsters/mushW/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/mushW/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/mushW/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/mushW/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/plank/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/plank/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/plank/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/plank/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/poopSmall/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/poopSmall/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/poopSmall/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/poopSmall/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/ratB/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/ratB/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/ratB/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/ratB/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/slimeG/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/slimeG/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/slimeG/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/slimeG/walk.gif)
- [death.gif](https://idleontoolbox.com/monsters/snakeG/death.gif)
- [idle.gif](https://idleontoolbox.com/monsters/snakeG/idle.gif)
- [static.png](https://idleontoolbox.com/monsters/snakeG/static.png)
- [walk.gif](https://idleontoolbox.com/monsters/snakeG/walk.gif)

## 3. Embedded drop-category sprites

These are embedded base64 images in `index.html`, not external URLs:
- `MOB_DROP_RARE_SPRITE`: Rare Drops classification icon.
- `MOB_DROP_SUPER_RARE_SPRITE`: Super Rare Drops classification icon.

## 4. Library classification sprites

The following URLs are assigned to classification records in `LIBRARY_CLASSIFICATIONS`.

- [CardsA0.png](https://idleontoolbox.com/data/CardsA0.png)
- [Coins5.png](https://idleontoolbox.com/data/Coins5.png)

### Base Drops coin denomination sprites

All 15 coin denominations belong to the **Base Drops** classification. They are denominations of the single Coins drop entry (`drop-coins`), rather than 15 separate drop-item records. Each denomination has its own sprite:

- Copper — [Coins1.png](https://idleontoolbox.com/data/Coins1.png)
- Silver — [Coins2.png](https://idleontoolbox.com/data/Coins2.png)
- Gold — [Coins3.png](https://idleontoolbox.com/data/Coins3.png)
- Platinum — [Coins4.png](https://idleontoolbox.com/data/Coins4.png)
- Dementia — [Coins5.png](https://idleontoolbox.com/data/Coins5.png)
- Void — [Coins6.png](https://idleontoolbox.com/data/Coins6.png)
- Lustre — [Coins7.png](https://idleontoolbox.com/data/Coins7.png)
- Starfire — [Coins8.png](https://idleontoolbox.com/data/Coins8.png)
- Dreadlo — [Coins9.png](https://idleontoolbox.com/data/Coins9.png)
- Godshard — [Coins10.png](https://idleontoolbox.com/data/Coins10.png)
- Sunder — [Coins11.png](https://idleontoolbox.com/data/Coins11.png)
- Tydal — [Coins12.png](https://idleontoolbox.com/data/Coins12.png)
- Marbiglass — [Coins13.png](https://idleontoolbox.com/data/Coins13.png)
- Orberal — [Coins14.png](https://idleontoolbox.com/data/Coins14.png)
- Eclipse — [Coins15.png](https://idleontoolbox.com/data/Coins15.png)

The Base Drops classification sprite remains Coins5.png; the list above documents the full denomination sprite family used by the Coins drop entry.
- [ConsoleChip0.png](https://idleontoolbox.com/data/ConsoleChip0.png)
- [Copper.png](https://idleontoolbox.com/data/Copper.png)
- [EquipmentShirts10.png](https://idleontoolbox.com/data/EquipmentShirts10.png)
- [EquipmentStatues1.png](https://idleontoolbox.com/data/EquipmentStatues1.png)
- [Fish1.png](https://idleontoolbox.com/data/Fish1.png)
- [OakTree.png](https://idleontoolbox.com/data/OakTree.png)
- [PremiumGem.png](https://idleontoolbox.com/data/PremiumGem.png)
- [SmithingRecipes1.png](https://idleontoolbox.com/data/SmithingRecipes1.png)
- [TalentBook1.png](https://idleontoolbox.com/data/TalentBook1.png)
- [aVials1.png](https://idleontoolbox.com/data/aVials1.png)
- [static.png](https://idleontoolbox.com/monsters/mushG/static.png)

### Classification records

- `{id:"class-star-talent",name:"Star Talents",sprite:"https://idleontoolbox.com/data/TalentBook1.png",description:"Talents in the Star Talent system.",members:["exp-converter","convert-better-darnit","attacks-on-simmer"]}`
- `{id:"class-mining",name:"Mining",sprite:"https://idleontoolbox.com/data/Copper.png",description:"The Mining gathering skill and its related talents and mechanics.",members:["big-pick"]}`
- `{id:"class-fishing",name:"Fishing",sprite:"https://idleontoolbox.com/data/Fish1.png",description:"The Fishing gathering skill and its related talents and mechanics.",members:["worming-undercover"]}`
- `{id:"class-choppin",name:"Choppin'",sprite:"https://idleontoolbox.com/data/OakTree.png",description:"The Choppin' gathering skill and its related talents and mechanics.",members:["log-on-logs"]}`
- `{id:"class-cards",name:"Cards",sprite:"https://idleontoolbox.com/data/CardsA0.png",description:"Cards provide bonuses when equipped. Some Lab chips double bonuses in specific card slots.",members:["sandy-pot-card","forest-fibre-card"]}`
- `{id:"class-vials",name:"Vials",sprite:"https://idleontoolbox.com/data/aVials1.png",description:"Vials provide bonuses associated with collected resources and vial progression.",members:["thumb-pow"]}`
- `{id:"class-vial-bonus",name:"Vial Bonus",sprite:"https://idleontoolbox.com/data/aVials1.png",description:"Bonuses and systems that increase the effects supplied by Vials.",members:["thumb-pow","vial-mastery","vial-overtune","my-1st-chemistry-set"]}`
- `{id:"class-bundles",name:"Bundles",sprite:"https://idleontoolbox.com/data/PremiumGem.png",description:"Premium bundles containing grouped account or progression rewards.",members:["pot-of-gold-pack"]}`
- `{id:"class-chip",name:"Chip",sprite:"https://idleontoolbox.com/data/ConsoleChip0.png",description:"Laboratory chips that provide effects while equipped in the Lab.",members:["omega-motherboard","omega-nanochip"]}`
- `{id:"class-mobs",name:"Mobs",sprite:"https://idleontoolbox.com/monsters/mushG/static.png",description:"Monsters encountered throughout Idleon. The Green Mushroom represents the first mob.",members:["mob-crystal-carrot","mob-wood-mushroom","mob-carrotman","mob-slime","mob-baby-boa","mob-gigafrog","mob-poop","mob-rat","mob-wode-board","mob-glublin"]}`
- `{id:"class-statues",name:"Statues",sprite:"https://idleontoolbox.com/data/EquipmentStatues1.png",description:"Statues collected from monster drops and used to provide account bonuses.",members:["statue-power","statue-speed","statue-mining","statue-feasty","statue-health","statue-lumberbob","statue-beholder","statue-bullseye"]}`
- `{id:"class-equipment",name:"Equipment",sprite:"https://idleontoolbox.com/data/EquipmentShirts10.png",description:"Wearable equipment items, separate from the recipes that unlock them.",members:["equipment-fur-shirt"]}`
- `{id:"class-recipe",name:"Recipe",sprite:"https://idleontoolbox.com/data/SmithingRecipes1.png",description:"Anvil recipes that unlock craftable items.",members:["drop-beginner-recipe-fur-shirt"]}`
- `{id:"class-rare-drops",name:"Rare Drops",sprite:MOB_DROP_RARE_SPRITE,description:"Rare drops are additional drops rolled separately from a monster’s or boss’s base drop table. The number of rolls and possible drops depend on the enemy defeated.",members:["drop-beginner-recipe-copper-band","drop-white-headband","drop-give-up-on-life-pants","drop-anvil-zoomer-stamp","drop-cloudsound-follower","drop-power-statue","drop-average-strength-potion","drop-bottled-town-teleport","drop-tattered-cloth","drop-time-thingy","drop-health-statue","drop-beginner-recipe-steel-band","drop-tool-upgrade-stone-ii","drop-armor-upgrade-stone-i","drop-tool-upgrade-stone-i","drop-high-iq-lumber-stamp","drop-small-speed-potion","drop-book-stamp","drop-grass-leaf","drop-weapon-upgrade-stone-i","drop-small-strength-potion","drop-smart-dirt-stamp","drop-speed-statue","drop-feasty-statue","drop-beholder-statue","drop-mining-statue","drop-lumberbob-statue","drop-bullseye-statue","drop-small-life-potion","drop-small-mana-potion"]}`
- `{id:"class-mega-rare-drops",name:"Super Rare Drops",sprite:MOB_DROP_SUPER_RARE_SPRITE,description:"Super Rare Drops are especially uncommon drops rolled separately from an enemy’s base drop table.",members:["drop-lucky-lad","drop-silver-pen","drop-special-talent-book-roll-da-dice-lv-100","drop-talent-point-reset-fragment","drop-special-talent-book-attacks-on-simmer-lv-50","drop-golden-nomwich","drop-mystery-upgrade-stone-i"]}`
- `{"id":"class-base-drops","name":"Base Drops","sprite":"https://idleontoolbox.com/data/Coins5.png","description":"Items recorded in the base drop tables of the ten Blunder Hills mobs.","members":["drop-coins","drop-crystal-carrot-card","drop-crystallin","drop-special-talent-book-quest-chungus-lv-100","drop-red-frisbee","drop-woodular-circle","drop-wood-mushroom-card","drop-carrot-cube","drop-carrotman-card","drop-carrot-launcher","drop-slime-sludge","drop-slime-card","drop-beginner-recipe-goo-galoshes","drop-special-talent-book-bored-to-death-lv-100","drop-toxic-sludge","drop-beginner-recipe-dooble-goopi","drop-snake-skin","drop-baby-boa-card","drop-beginner-recipe-charred-pendant","drop-cheezy-pizza","drop-strange-rock","drop-longsword-stamp","drop-snakeskinventory-bag","drop-bullfrog-horn","drop-gigafrog-card","drop-battleaxe-stamp","drop-hot-dog","drop-average-life-potion","drop-kapow-stamp","drop-bronze-obol-of-pop","drop-corn-kernels","drop-poop-card","drop-golden-plop","drop-beginner-recipe-bandito-pantaloon","drop-corporatube-sub","drop-rats-tail","drop-rat-card","drop-employment-statistics","drop-instablab-follower","drop-plank","drop-wode-board-card","drop-beginner-recipe-bleached-designer-wode-patch-pants","drop-wood-board-bone","drop-planktop","drop-glublin-ear","drop-glublin-card","drop-helmet-upgrade-stone-i","drop-beginner-recipe-fur-shirt"]}`

## 5. Other Idleon Toolbox item, talent, UI, and drop-table sprites

Additional unique `/data/` sprites referenced elsewhere in the site source, including talent icons, navigation/UI icons, Library item sprites, mob drop-table entries, target-level iconography, and supporting mechanics.

- [CardsA10.png](https://idleontoolbox.com/data/CardsA10.png)
- [CardsA11.png](https://idleontoolbox.com/data/CardsA11.png)
- [CardsA14.png](https://idleontoolbox.com/data/CardsA14.png)
- [CardsA16.png](https://idleontoolbox.com/data/CardsA16.png)
- [CardsA4.png](https://idleontoolbox.com/data/CardsA4.png)
- [CardsA5.png](https://idleontoolbox.com/data/CardsA5.png)
- [CardsA6.png](https://idleontoolbox.com/data/CardsA6.png)
- [CardsA7.png](https://idleontoolbox.com/data/CardsA7.png)
- [CardsA8.png](https://idleontoolbox.com/data/CardsA8.png)
- [CardsA9.png](https://idleontoolbox.com/data/CardsA9.png)
- [CardsB1.png](https://idleontoolbox.com/data/CardsB1.png)
- [CardsC7.png](https://idleontoolbox.com/data/CardsC7.png)
- [ConTower1.png](https://idleontoolbox.com/data/ConTower1.png)
- [ConsoleChip20.png](https://idleontoolbox.com/data/ConsoleChip20.png)
- [ConsoleChip21.png](https://idleontoolbox.com/data/ConsoleChip21.png)
- [CraftMat5.png](https://idleontoolbox.com/data/CraftMat5.png)
- [EquipmentBows4.png](https://idleontoolbox.com/data/EquipmentBows4.png)
- [EquipmentHats5.png](https://idleontoolbox.com/data/EquipmentHats5.png)
- [EquipmentPants10.png](https://idleontoolbox.com/data/EquipmentPants10.png)
- [EquipmentPants15.png](https://idleontoolbox.com/data/EquipmentPants15.png)
- [EquipmentPants23.png](https://idleontoolbox.com/data/EquipmentPants23.png)
- [EquipmentPendant34.png](https://idleontoolbox.com/data/EquipmentPendant34.png)
- [EquipmentRings14.png](https://idleontoolbox.com/data/EquipmentRings14.png)
- [EquipmentRings2.png](https://idleontoolbox.com/data/EquipmentRings2.png)
- [EquipmentRings3.png](https://idleontoolbox.com/data/EquipmentRings3.png)
- [EquipmentShirts19.png](https://idleontoolbox.com/data/EquipmentShirts19.png)
- [EquipmentShirts21.png](https://idleontoolbox.com/data/EquipmentShirts21.png)
- [EquipmentShoes7.png](https://idleontoolbox.com/data/EquipmentShoes7.png)
- [EquipmentStatues14.png](https://idleontoolbox.com/data/EquipmentStatues14.png)
- [EquipmentStatues15.png](https://idleontoolbox.com/data/EquipmentStatues15.png)
- [EquipmentStatues2.png](https://idleontoolbox.com/data/EquipmentStatues2.png)
- [EquipmentStatues3.png](https://idleontoolbox.com/data/EquipmentStatues3.png)
- [EquipmentStatues4.png](https://idleontoolbox.com/data/EquipmentStatues4.png)
- [EquipmentStatues5.png](https://idleontoolbox.com/data/EquipmentStatues5.png)
- [EquipmentStatues7.png](https://idleontoolbox.com/data/EquipmentStatues7.png)
- [FoodG4.png](https://idleontoolbox.com/data/FoodG4.png)
- [FoodHealth2.png](https://idleontoolbox.com/data/FoodHealth2.png)
- [FoodHealth3.png](https://idleontoolbox.com/data/FoodHealth3.png)
- [FoodPotGr1.png](https://idleontoolbox.com/data/FoodPotGr1.png)
- [FoodPotMana1.png](https://idleontoolbox.com/data/FoodPotMana1.png)
- [FoodPotOr1.png](https://idleontoolbox.com/data/FoodPotOr1.png)
- [FoodPotOr2.png](https://idleontoolbox.com/data/FoodPotOr2.png)
- [FoodPotRe1.png](https://idleontoolbox.com/data/FoodPotRe1.png)
- [FoodPotRe2.png](https://idleontoolbox.com/data/FoodPotRe2.png)
- [Forest1.png](https://idleontoolbox.com/data/Forest1.png)
- [Forest2.png](https://idleontoolbox.com/data/Forest2.png)
- [Forest3.png](https://idleontoolbox.com/data/Forest3.png)
- [InvBag100.png](https://idleontoolbox.com/data/InvBag100.png)
- [Jungle1.png](https://idleontoolbox.com/data/Jungle1.png)
- [Jungle2.png](https://idleontoolbox.com/data/Jungle2.png)
- [Jungle3.png](https://idleontoolbox.com/data/Jungle3.png)
- [LabBonus10.png](https://idleontoolbox.com/data/LabBonus10.png)
- [Leaf1.png](https://idleontoolbox.com/data/Leaf1.png)
- [ObolBronzePop.png](https://idleontoolbox.com/data/ObolBronzePop.png)
- [OilBarrel2.png](https://idleontoolbox.com/data/OilBarrel2.png)
- [Quest115.png](https://idleontoolbox.com/data/Quest115.png)
- [Quest12.png](https://idleontoolbox.com/data/Quest12.png)
- [Quest14.png](https://idleontoolbox.com/data/Quest14.png)
- [Quest15.png](https://idleontoolbox.com/data/Quest15.png)
- [Quest21.png](https://idleontoolbox.com/data/Quest21.png)
- [Quest22.png](https://idleontoolbox.com/data/Quest22.png)
- [Quest23.png](https://idleontoolbox.com/data/Quest23.png)
- [Quest24.png](https://idleontoolbox.com/data/Quest24.png)
- [Quest7.png](https://idleontoolbox.com/data/Quest7.png)
- [ResetFrag.png](https://idleontoolbox.com/data/ResetFrag.png)
- [Sewers1.png](https://idleontoolbox.com/data/Sewers1.png)
- [Sewers1b.png](https://idleontoolbox.com/data/Sewers1b.png)
- [Sewers2.png](https://idleontoolbox.com/data/Sewers2.png)
- [SilverPen.png](https://idleontoolbox.com/data/SilverPen.png)
- [SmithingHammerChisel.png](https://idleontoolbox.com/data/SmithingHammerChisel.png)
- [StampA10.png](https://idleontoolbox.com/data/StampA10.png)
- [StampA13.png](https://idleontoolbox.com/data/StampA13.png)
- [StampA7.png](https://idleontoolbox.com/data/StampA7.png)
- [StampA8.png](https://idleontoolbox.com/data/StampA8.png)
- [StampB11.png](https://idleontoolbox.com/data/StampB11.png)
- [StampB3.png](https://idleontoolbox.com/data/StampB3.png)
- [StampB9.png](https://idleontoolbox.com/data/StampB9.png)
- [StampC3.png](https://idleontoolbox.com/data/StampC3.png)
- [StoneA1.png](https://idleontoolbox.com/data/StoneA1.png)
- [StoneHelm1.png](https://idleontoolbox.com/data/StoneHelm1.png)
- [StoneT1.png](https://idleontoolbox.com/data/StoneT1.png)
- [StoneT2.png](https://idleontoolbox.com/data/StoneT2.png)
- [StoneW1.png](https://idleontoolbox.com/data/StoneW1.png)
- [StoneZ1.png](https://idleontoolbox.com/data/StoneZ1.png)
- [Timecandy1.png](https://idleontoolbox.com/data/Timecandy1.png)
- [Timecandy2.png](https://idleontoolbox.com/data/Timecandy2.png)
- [Timecandy3.png](https://idleontoolbox.com/data/Timecandy3.png)
- [Timecandy4.png](https://idleontoolbox.com/data/Timecandy4.png)
- [Timecandy5.png](https://idleontoolbox.com/data/Timecandy5.png)
- [Timecandy6.png](https://idleontoolbox.com/data/Timecandy6.png)
- [TreeInterior1b.png](https://idleontoolbox.com/data/TreeInterior1b.png)
- [Trophy2.png](https://idleontoolbox.com/data/Trophy2.png)
- [UISkillIcon100.png](https://idleontoolbox.com/data/UISkillIcon100.png)
- [UISkillIcon115.png](https://idleontoolbox.com/data/UISkillIcon115.png)
- [UISkillIcon12.png](https://idleontoolbox.com/data/UISkillIcon12.png)
- [UISkillIcon32.png](https://idleontoolbox.com/data/UISkillIcon32.png)
- [UISkillIcon460.png](https://idleontoolbox.com/data/UISkillIcon460.png)
- [UISkillIcon624.png](https://idleontoolbox.com/data/UISkillIcon624.png)
- [UISkillIcon626.png](https://idleontoolbox.com/data/UISkillIcon626.png)
- [UISkillIcon630.png](https://idleontoolbox.com/data/UISkillIcon630.png)
- [UISkillIcon90.png](https://idleontoolbox.com/data/UISkillIcon90.png)
- [VaultUpg4.png](https://idleontoolbox.com/data/VaultUpg4.png)
- [VaultUpg42.png](https://idleontoolbox.com/data/VaultUpg42.png)
- [bon_u.png](https://idleontoolbox.com/data/bon_u.png)
- [rtt0.png](https://idleontoolbox.com/data/rtt0.png)



## 6. Testing-branch additions

The following image URLs are referenced by the testing branch's current `index.html` but were not present in the revision-branch registry baseline. They are recorded here as additional sprite/image assets. Source references are confirmed; remote image appearance has not been independently browser-verified.

### Glunko Supreme

- **Glunko Supreme idle animation** — [idle.gif](https://idleontoolbox.com/monsters/slimeBz/idle.gif)  
  Usage: landing-page mascot (`index.html`, line 719).
- **Glunko Supreme static fallback** — [static.png](https://idleontoolbox.com/monsters/slimeBz/static.png)  
  Usage: fallback image for the landing-page mascot if the animation fails to load.

### Other testing-branch additions

- **Rift sprite** — [Rift_6.png](https://idleontoolbox.com/etc/Rift_6.png)  
  Usage: Library entry sprite.
- **Skill experience icon** — [XPskill.png](https://idleontoolbox.com/data/XPskill.png)  
  Usage: referenced in testing-branch interface.
- **Experience icon** — [XP.png](https://idleontoolbox.com/data/XP.png)  
  Usage: referenced in testing-branch interface.
- **Death Note skull** — [Death-Note-Skull-1.png](https://idleon.guide/wp-content/uploads/Death-Note-Skull-1.png)  
  Usage: referenced in testing-branch interface.
- **Frozen landscape background** — [bg_2.png](https://idleontoolbox.com/etc/bg_2.png)  
  Usage: selected testing-branch landing-page background asset reference.

## 7. Identified sprites for planned calculators

No additional planned calculator sprites are currently catalogued in this section. Power Strike has moved into the active website sprite inventory above.

## 8. Registry maintenance rules

- A sprite can serve multiple roles. The same item may appear in a Library entry and a mob drop table.
- Classification sprites represent categories; they are not interchangeable with individual item sprites. Cards uses its dedicated Cards classification sprite, while individual card entries retain their own card sprites.
- Mob sprites are grouped separately because their static and animated assets use the `/monsters/` path.
- When adding a sprite, record its classification, display name, exact source URL, usage location, and visual-verification status.
- Mark uncertain candidates as unverified until previewed. Do not silently replace verified URLs with search-result guesses.

## 9. Not included

The 15-denomination coin sprite family is documented under the Base Drops classification above. Its inclusion records the denomination-to-asset reference set; it does not imply that all 15 sprites are currently referenced as separate image URLs in index.html.

---

*Generated from a source scan of the current branch's `index.html`. Re-scan after future sprite additions to keep this registry synchronized.*


## 10. Player Menu assets (testing branch)

### Class cutouts

The 19 replacement cutouts below are user-provided assets. Their class names and `CharacterClass_i` IDs were cross-checked against Morta1 / [IdleonToolbox class promotion data](https://github.com/Morta1/IdleonToolbox/blob/main/data/website-data/classPromotions.json). The image-to-class assignments were matched by inspecting the uploaded artwork and the user's supplied class order.

| Character class | CharacterClass value | Local asset |
|---|---:|---|
| Warrior | 7 | `warrior.png` |
| Archer | 19 | `archer.png` |
| Mage | 31 | `mage.png` |
| Beginner | 1 | `beginner.png` |
| Journeyman | 2 | `journeyman.png` |
| Barbarian | 8 | `barbarian.png` |
| Squire | 9 | `squire.png` |
| Hunter | 21 | `hunter.png` |
| Bowman | 20 | `bowman.png` |
| Shaman | 33 | `shaman.png` |
| Wizard | 32 | `wizard.png` |
| Maestro | 3 | `maestro.png` |
| Siege Breaker | 22 | `siege_breaker.png` |
| Blood Berserker | 10 | `blood_berserker.webp` |
| Divine Knight | 12 | `divine_knight.png` |
| Beast Master | 25 | `beast_master.png` |
| Bubonic Conjuror | 36 | `bubonic_conjuror.png` |
| Elemental Sorcerer | 34 | `elemental_sorcerer.png` |
| Voidwalker | 4 | `voidwalker.png` |
| Death Bringer | 14 | `death-bringer.png` |
| Royal Guardian | 16 | `royal-guardian.png` |
| Wind Walker | 29 | `wind-walker.png` |
| Arcane Cultist | 40 | `arcane-cultist.png` |

The four pre-existing cutouts for Death Bringer, Royal Guardian, Wind Walker, and Arcane Cultist were retained. The 19 older placeholder cutouts were removed after the Player Menu references were updated.

These local class images are user-provided assets, not assets authored by Morta1.

**Four-file filename/content correction (2027-01-02):** The original artwork was stored under mismatched filenames. The four PNG contents were cycled so each filename now matches its pictured class: `barbarian.png` contains Barbarian artwork, `divine_knight.png` contains Divine Knight artwork, `maestro.png` contains Maestro artwork, and `beginner.png` contains Beginner artwork. The Player Menu `classCutouts` mapping in `index.html` was aligned to those canonical filenames (CharacterClass values 8, 12, 3, and 1 respectively). This corrects the file contents and runtime references together; it does not change the other class assets.

### Corrected world backgrounds

All seven source images were visually inspected. The old W1, W2 and W4 IDs were wrong and have been replaced with matching visual assets.

| World | Correct background ID | Local file | Verified visual |
|---|---:|---|---|
| Blunder Hills | 6 | `blunder-hills.png` | Green hills and mountain range |
| Yum-Yum Desert | 9 | `yum-yum-desert.png` | Sandy desert |
| Frostbite Tundra | 16 | `frostbite-tundra.png` | Snowy pines and frozen ground |
| Hyperion Nebula | 8 | `hyperion-nebula.png` | Purple cosmic nebula |
| Smolderin' Plateau | 25 | `smolderin-plateau.png` | Volcanic lava landscape |
| Spirit Valley | 27 | `spirit-valley.png` | Lush green valley |
| Shimmering Deep | 32 | `shimmering-deep.png` | Underwater seascape |

**Source attribution:** Background IDs and images are sourced from Morta1 / [IdleonToolbox](https://github.com/Morta1/IdleonToolbox). Source URLs are recorded in `assets/world-backgrounds/world-backgrounds.json`.

### AFK target sprite registry

The Player Menu resolves sprites by the exact `AFKtarget_i` key, rather than using one generic image for an entire activity type.

- **425 of 434 target metadata entries** have an exact registered image.
- **336** use dedicated `public/afk_targets/{display-name}.png` assets.
- **89** use exact `public/monsters/{AFKtarget}/static.png` assets.
- Nine entries have no matching source image: Nightmare Amarok and the eight Legendary Chest entries.
- Flintil (`AFKtarget_i = "Ore2"`) resolves to its own Flintil sprite, not Copper.

The exact key-to-URL mappings are stored in `window.IDLEON_PLAYER_MENU_DATA.targetSpriteFiles` in `index.html`. These extracted sprite assets and target names are credited to Morta1 / [IdleonToolbox](https://github.com/Morta1/IdleonToolbox). This does not attribute the user's experiments or our derived UI logic to Morta1.

### Verification status

- The 19 new cutout files and their class assignments: visually inspected and cross-checked against the class IDs and promotion data.
- Four existing advanced-class cutouts: preserved.
- The 19 old cutout files: removed from this testing branch.
- World background visuals: inspected.
- AFK target sprite paths: checked against the Morta1 repository tree.
- Live browser rendering: not yet tested.
