# PoE2 1.0 (Conquerors of Wraeclast) — Crafting & Currency Knowledge File

**Research limits (read first).** Written 2026-12-30 from WebSearch summaries only. Direct page fetches failed (poe2db.tw, mobalytics.gg, and other hosts did not resolve in this sandbox), so poe2db, poe2wiki and Maxroll were NOT read directly. Most facts below come from third-party 1.0 guides and are tagged by confidence:
- **[V]** several sources agree
- **[1S]** single source
- **[C]** sources conflict
- **[U]** unverified (my general knowledge or a gap)

Mod weights and exact odds are deliberately NOT given except where a source quoted them. Re-verify against poe2db and the in-game tooltip before treating any number as authoritative. Several guides mix pre-1.0 patches (0.3 to 0.5), so version drift is a real risk.

---
## 1. Item basics
Sources: https://conquestcapped.com/guides/path-of-exile-2/crafting/ , https://gamertagmythras.com/blog/path-of-exile-2/path-of-exile-2-crafting-guide

- **Rarity ladder** [V]: Normal (no mods) -> Magic (up to 1 prefix + 1 suffix) -> Rare -> Unique. Rares hold up to 3 prefixes + 3 suffixes (6 mods) [U: the search could not confirm "3/3" explicitly, but it is the standard PoE2 rule]. Uniques are not craftable with ordinary orbs.
- **Mod slots**: prefix, suffix, or hybrid (one mod with two stat lines). A hybrid occupies a single prefix or suffix slot. Which slot it uses is shown on poe2db [U].
- **Mod tiers and item level**: each tier has a "mod level". The mod level is the minimum item level at which the tier can roll [1S, conquestcapped mod-weights page: https://conquestcapped.com/guides/path-of-exile-2/mod-weights/]. T1 is the highest tier. Higher tiers need higher item level, so drop level and ilvl gate the best tiers.
- **Weights**: each mod has a spawn weight within its item-base pool. The odds of a specific mod are weight / (sum of the weights of all currently legal mods). Mods already on the item, the same mod group, and mods filtered by Greater/Perfect floors or omens are excluded from the pool.
- **Estimating odds** (method, no invented numbers):
  1. Get the weight list for the base and ilvl from poe2db's Modifiers table.
  2. Remove illegal mods (same group already present, wrong affix type if an omen forces one, below the min-mod-level floor).
  3. P(mod) = its weight / pool total.
  4. Multiply across independent steps. Expected attempts = 1/P.
  5. Price the attempt using Currency Exchange rates.
- **Worked example from one guide [1S, illustrative only, boots]**: Greater Exalted (floor 35) pool total 13,000; Perfect Exalted (floor 50) pool total 7,000. Without an omen, the suffix side is about two thirds of the pool, so most Exalts add a suffix. A Sinistral omen removes the suffix weight, leaving only the 28,000 prefix weight in the unfloored pool. Source: https://conquestcapped.com/guides/path-of-exile-2/mod-weights/. Do not generalise these figures.

## 2. Currency orbs (1.0)
Sources: https://arpgdb.com/path-of-exile-2/guides/currency-guide/ , https://metaroad.gg/poe2/walkthroughs/poe2-currency-guide , https://guides-factory.com/guides/poe2-currency-guide , https://allthings.how/path-of-exile-2-currency/ , https://gamertagmythras.com/blog/path-of-exile-2/path-of-exile-2-currency-guide

Counts of basic currency items vary by source (53 on conquestcapped, 65 on Game8) [C]. Stack sizes: Transmutation 40, Augmentation 30, the rest 20 [1S].

| Orb | Effect | Notes |
|---|---|---|
| Orb of Transmutation | Normal -> Magic with 1 random mod | [V] |
| Orb of Augmentation | Adds a mod to a Magic item that has an open slot | [V] |
| Regal Orb | Magic -> Rare, keeps existing mods and adds one | [V] |
| Orb of Alchemy | Normal (also Magic per one source) -> Rare with 4 random mods, discarding old mods | [1S, metaroad/arpgdb; confirm Magic-input on poe2db] |
| Exalted Orb | Adds 1 random mod to a Rare with an open slot (max 6 mods) | [V] |
| Chaos Orb | Removes 1 random mod and adds 1 new random mod on a Rare | [V] |
| Orb of Annulment | Removes 1 random mod | [V] |
| Divine Orb | Rerolls the numeric values of existing mods, within tier ranges | [V]; main trade currency |
| Fracturing Orb | Locks 1 random mod on a Rare so it cannot be removed or rerolled | See section 6 |
| Artificer's Orb | Adds an augment (rune/core) socket | See section 5 |
| Vaal Orb | Corrupts the item with an unpredictable outcome | See section 7 |
| Orb of Chance | Normal -> Unique, or destroys the item | [1S, conquestcapped] |
| Architect's Orb | Double-corrupts an already-corrupted item; can destroy it | [1S, timesaver.gg, patch 0.5.3; check 1.0] |

- **Greater / Perfect variants** (Transmutation, Augmentation, Regal, Exalted, Chaos) [V]: they add only mods at or above a minimum mod level. For Regal/Exalted/Chaos the floors are Greater 35 and Perfect 50. For Transmutation/Augmentation the floors are 44 (Greater) and 70 (Perfect) [1S, https://poe2crafting.com/guides/poe2-greater-perfect-orbs , plus conquestcapped]. Drop levels: Greater Exalted 72, Perfect Exalted 79, basic Exalted 5 [1S, via a search summary of poe2db data]. Perfect Chaos also removes only mods below the floor? [U: unconfirmed, so do not assume it].
- **Other items** [U: names only; check poe2db]: Catalysts (quality for jewellery), Fluxes (changed in 1.0), Orb of Extraction (returns an augment, destroys the item, per allthings.how), Masterwork Rune (Greater -> Perfect rune), Orbs of Sacrifice (mentioned in a 0.5.4 guide). Shards exist for the orbs.
- **Exalted/Chaos/Annul remove or add at random** unless an omen constrains them (section 4).

## 3. Essences
Sources: https://www.poe2wiki.net/wiki/Essence , https://exiledb.com/essences (lists 82 essences in 1.0.0), https://poe2.stratlore.com/en/items/essences/ , https://cfnboost.com/blog/path-of-exile-2/guides/poe-2-essences-guide , https://poecraftingsolver.com/guides/essences/

- Tiers [1S]: Lesser, normal, Greater, Perfect. One source gives area-level drops from 20 (Lesser), 40 (normal), 60 (Greater), 72 (Perfect) [1S, unverified].
- Normal/Lesser/Greater essences upgrade a Magic item to Rare with a guaranteed mod [V, per mobalytics SSF guide]. Mobalytics also says essence plus omen gives more deterministic crafting.
- **Perfect essences** [1S]: used on a Rare. A random existing mod is removed, with equal odds for each, then the essence's guaranteed mod is added. The Omens of Sinistral/Dextral Crystallisation choose whether a prefix or a suffix is removed.
- Examples seen: Perfect Essence of Sorcery (removes a random mod; guaranteed +level of Spell Skills on Focus/Wand/Staff); Perfect Essence of Command (sceptre: Aura Skills 15-20% increased Magnitudes). Essences of Flames, Ice, Electricity and Abrasion are confirmed to exist at Perfect level.
- "Essence of the Sanguar" exists in 1.0 (cfnboost title only) [U: effect unknown].
- Not confirmed to exist in PoE2 1.0: Hysteria, Delirium, Horror, Insanity. I could not find them, so treat them as likely PoE1-only.
- **Gap**: no complete essence -> guaranteed-mod table. Use https://exiledb.com/essences or poe2db.

## 4. Omens
Sources: https://conquestcapped.com/guides/path-of-exile-2/omens-list/ , https://dving.net/guides/poe-2-omens-guide , https://poe2.mgn.gg/omens-and-essences-list , https://www.gamesteed.org/guide/path-of-exile-2-all-omens , https://mobalytics.gg/poe-2/guides/omen-crafting

Omens are consumables. You activate one, and the next qualifying orb or bone you use is modified. They drop from Ritual and later content [1S, sportskeeda]. Confirmed (via search summaries):
- **Omen of Whittling**: Chaos Orb removes the lowest-level mod [V].
- **Omen of Sinistral Erasure / Dextral Erasure**: Chaos Orb removes only prefixes / only suffixes [V].
- **Omen of Sinistral / Dextral Exaltation**: Exalted Orb adds only a prefix / only a suffix. The Sinistral version is quoted in one worked example [1S].
- **Omen of Homogenising Exaltation (and Coronation)**: new mod shares a tag with an existing mod [C: one source says Exalted-only; another says both bias toward existing tags].
- **Omen of Sinistral / Dextral Crystallisation**: Perfect essence removes a prefix / suffix [1S].
- **Omen of Light**: Annulment removes only Desecrated mods [V, two sources].
- **Faction omens** (desecration): Omen of the Liege (Amanamu), Omen of the Sovereign (Ulaman), Omen of the Blackblooded (Kurgal) force the Lich mod pool [1S, one search summary].
- **Omen of Abyssal Echoes**: lets you reroll the reveal options once [1S].
- **Gap**: the full 1.0 omen list (conquestcapped lists many, plus "Sagas") was not retrieved. I did not confirm names like Sinistral Necromancy or Greater/Lesser versions. Pull the list from https://conquestcapped.com/guides/path-of-exile-2/omens-list/ or poe2db.

## 5. Sockets, runes, soul cores, Artificer's Orb
Sources: https://maxroll.gg/poe2/resources/runes-and-soul-cores , https://allthings.how/path-of-exile-2-crafting-guide/ , https://ninthskygames.com/en/poe2/guides/poe2-runes-soul-cores-idols-guide , https://poe2.stratlore.com/en/items/runes-and-soul-cores/

- Runes and Soul Cores ("augments") go into augment sockets and give stats that vary by slot (weapon / armour / caster items) [V]. Full per-slot tables are on Maxroll and ninthskygames.
- **Artificer's Orb** adds an augment socket. It is crafted from 10 Artificer's Shards at the Salvage Bench, and salvaging already-socketed gear yields shards [1S, allthings.how; gamertagmythras agrees on salvage]. Valid items: martial weapons, wands, staves, armour [C: another source says it cannot add sockets to caster weapons; jewellery gets none].
- **Default socket caps** [1S]: body armour and two-handed weapons 2, one-handers/helmets/gloves/boots 1 [U: sources disagree with older 0.x values].
- **Merging** [1S]: three matching runes combine into the next tier. A Masterwork Rune is needed to turn a Greater rune into a Perfect one.
- **Removal**: an augment cannot simply be taken out. Overwriting destroys the old augment, and the Orb of Extraction returns the augment but destroys the item [1S].
- **Soul Cores**: stronger and costlier than runes. Many have "Limited to: 1" [1S]. The Trial of Chaos source is probably pre-1.0 and may be wrong.
- Gap: exact rune tier levels (Lesser/Greater/Perfect), Desert/Iron/etc. effects and any 1.0 rune changes are not captured.

## 6. Fracturing, Desecration (Abyss), Forgemarks
Sources: https://bugfree.gg/guides/poe2-crafting-tricks-1-0 , https://www.exiledbench.com/blog/poe2-1-0-crafting-changes , https://blazingboost.com/path-of-exile/poe-2-reforging-guide , https://mobalytics.gg/poe-2/guides/abyss-crafting , https://conquestcapped.com/guides/path-of-exile-2/desecration-crafting/ , https://exiledb.com/mods/desecrated , https://poe2craft.com/guides/abyss-well-of-souls , https://exiledesk.com/en/blog/desecration-bone-types/

**Fracturing Orb** (1.0):
- Needs a Rare with at least 4 *fracturable* mods. Desecrated mods cannot be fractured and do not count [1S bugfree]. Earlier it needed any 4 mods.
- The fractured mod is permanent, and an item can hold only one fractured mod [1S].
- The mod is chosen at random, so expect to gamble. Improve the odds by shaping the pool first: strip unwanted mods with Annulment, or use a Perfect Chaos and omens to build toward a rare with 4 good mods.

**Desecration / Abyss** [V in broad terms]:
- Abyssal Bones add a hidden Desecrated mod to a Rare with an open slot. You then reveal it at the Well of Souls, choosing from options.
- Bone families by slot: Jawbone (weapons, quivers), Rib (armour), Collarbone (jewellery), Cranium (jewels) [1S].
- Bone grades: Gnawed (Rare items up to ilvl 64), Preserved (any ilvl), Ancient (min mod level about 40) [1S, "sources agree" per summary].
- There are 300 desecrated-only mods: 78 Ulaman, 84 Amanamu, 79 Kurgal [1S, exiledb 1.0.0]. All need ilvl 65 [C: another source says a patch made them appear regardless of ilvl with Preserved/Ancient bones].
- Omen of Light removes only desecrated mods with Annulment, which clears a bad reveal.
- Cannot use a bone on an item with a full mod set.
- Gap: exact reveal-option count, rerolling rules, Abyss lord mod lists.

**Reforging Bench / Forgemarks / Sanguar Resin** (1.0, Conquerors league):
- A 1.0 Reforging Bench uses Forgemarks (and Bloodvials/Bloodmarks per other guides) for targeted mod replacement. The rerolled mod becomes Fractured/locked [1S, blazingboost; C: exiledbench describes marks becoming "random fractured mods"].
- Forgemark tiers: Greater minimum mod level 35, Perfect 50 [1S].
- Patch 1.0.0c (Dec 16) renamed Crimson Copper, Leather and Silver to Sanguar Resin, Thread and Oil [1S, blazingboost summary].
- The bench is unlocked in Act 1 via the "Forged in Blood" quest [1S, Game8; naming conflicts with "Forgemaster's Bench" per exiledbench].
- Gap: Forgemark crafting costs, Sanguar Resin quantities, bench UI steps.

**Salvage Bench** [1S]: unlocked Act 1 ("Finding the Forge"). It breaks gear into quality currency; socketed gear returns Artificer's Shards. Source: https://overgear.com/guides/poe-2/crafting-guide/

## 7. Vaal Orb outcomes
Sources: https://www.switchbladegaming.com/path-of-exile-2/vaal-orb-outcomes/ , https://timesaver.gg/blog/poe2-double-corruption-guide , https://cfnboost.com/blog/path-of-exile-2/guides/poe-2-corruption-guide , https://mobalytics.gg/poe-2/guides/vaal-corrupting

- Corrupted items cannot be modified by any further currency [V]. A Vaal Orb cannot target a corrupted item; a second corruption needs an Architect's Orb (can destroy).
- **Gear/uniques**: four outcomes, about 25% each [1S-multi: switchblade, timesaver]: (1) no change but Corrupted, (2) a corruption-only enchant/implicit, (3) 1-3 Chaos-style rerolls (works on Magic), (4) an extra augment socket past the normal cap (martial weapons, body armour; wands, staves, rings, amulets, belts cannot).
- **Jewels/jewellery**: [C] mobalytics gives jewels 25% split including add/remove of a mod; switchblade lists rings/amulets/belts as about 50% no change. Do not rely on either figure.
- Odds vary by patch (0.5.x vs 1.0), so confirm in game or on poe2db.

## 8. Currency Exchange and Gold
- Currency Exchange is the in-game market for orbs. Per one guide, 1.0 changed only controller support and a rate-text fix [1S, https://overgear.com/guides/poe-2/currency-guide/]. Check live rates at https://poe.ninja or in game.
- Gold fees: NOT FOUND. I do not know the exchange's gold cost. Gold is also dropped in treasuries in the Conquerors league [1S, metaroad]. Gap.

## 9. Recipes (generic, labelled as such)
Everything here follows from the rules above and is NOT from a source-validated list. Tune it with real weights.
1. **Budget rare weapon/armour (campaign)**: buy a good base. Transmute, Augment, Regal, then Exalt to six mods. Use Gnawed bones for desecration up to ilvl 64. Essence on a Magic base gives a guaranteed mod when upgrading to Rare.
2. **Endgame rare (shape the pool)**: ilvl 82+ base. Alchemy for 4 mods. Annul bad mods (add Light only for desecrated ones). When 4 fracturable mods include the keeper, use a Fracturing Orb on a 4-mod item for a 25% chance per attempt in the best case (1 in 4) [U, derived]. Finish with Greater/Perfect Exalts, plus Sinistral/Dextral Exaltation to steer prefix/suffix.
3. **Essence + omen**: Perfect Essence with Sinistral/Dextral Crystallisation to remove only the affix side you want. This is a deterministic pattern for "one guaranteed mod without losing the other side" [1S].
4. **Desecration finish**: put the item with one open slot, apply Ancient/Preserved bone plus an Abyss faction omen, reveal at Well of Souls, and pick the best option.
5. **Final steps**: Divine Orb for roll maximisation. Add runes. Consider Vaal only if the downside is acceptable (section 7).
6. **Jewellery**: Catalyst for quality, Collarbone for desecration, Greater/Perfect Exalts, Fracturing as for armour. Jewellery cannot take Artificer sockets [1S].

## 10. Never do
- Never Vaal an item you are not willing to brick, and never use a Vaal on an uncrafted-but-valuable item hoping to "improve" it (about 25% no change, and the result is permanent).
- Do not Chaos or Exalt an item with a fractured/valuable T1 mod you have not locked without first fracturing or using an omen to protect it (omens such as Whittling / Erasure shield part of the item).
- Never Fracture a Rare with fewer than 4 fracturable mods and no plan. You waste the orb. Do not count desecrated mods.
- Do not use Annulment on an item that has a desecrated mod you want without the Omen of Light consideration (random removal can hit it).
- Do not spend Perfect orbs/essences on low-ilvl bases. Their floors (mod level 35/50) cannot roll at low ilvl, so check the pool first.
- Do not socket or overwrite augments on items you intend to Extract. Overwriting destroys the augment.
- Do not trust a single guide's weights or odds. Cross-check poe2db.

## 11. Key gaps (summary)
- No direct reads of poe2db, poe2wiki, Maxroll or patch notes (fetch blocked). The most authoritative sources are untouched.
- Missing: exact mod weights, the full orb list with every min-level rule, the omen master list, the essence guaranteed-mod table, rune tier effects, Forgemark/Sanguar Resin recipes, Currency Exchange gold costs, desecration reveal mechanics.
- Conflicts flagged inline: Vaal jewellery odds, Reforging Bench name, desecration ilvl requirement, Artificer's Orb item list, socket caps.
