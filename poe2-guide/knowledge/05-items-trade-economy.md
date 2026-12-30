# PoE2 Knowledge 05 — Items, Trade, Economy, Filters, Stash

Scope: Path of Exile 2 patch 1.0 / "Conquerors of Wraeclast" (1.0.1 dated 23 Dec 2026 by one source).
Research method: WebSearch only. WebFetch to poe2db.tw, poe-vault, vgtimes, pathofexile2hub was BLOCKED (host not in session allowlist), so poe2db/poe2wiki pages could not be read directly; search summaries only.

Confidence tags: [V] = seen in a search-result source this session; [B] = from background knowledge, NOT verified this session; [C] = sources conflict; [?] = unknown/needs in-game or poe2db check.
Many sources are third-party/gold-seller sites and some are pre-1.0 (early access). Treat numbers as provisional.

---

## 1. Release/patch context
- Sources disagree on 1.0 launch date: 8 Dec (patch notes published) vs 11 Dec (release) [C]. 1.0.1 patch ~23 Dec 2026; fixed stash/trade listing bugs, added Enriched Crimson Amulet and Enriched Bloodstone Amulet [V].
- Conquerors of Wraeclast variants: Standard, Hardcore, Solo Self-Found (SSF cannot trade or party) [V].
- Implicit changes in 1.0 apply only to newly found items; several crossbow, bow, spear, quarterstaff implicits differ vs early access [V, Conquest Capped].
- Sources: https://www.keengamer.com/articles/guides/path-of-exile-2-poe-2-1-0-patch-notes-all-major-changes/ , https://www.dsogaming.com/patches/path-of-exile-2-update-1-0-1-released-full-patch-notes/ , https://titanquisitor.com/2026/12/23/path-of-exile-2-update-1-0-1-patch-notes/ , https://conquestcapped.com/guides/path-of-exile-2/item-bases/

## 2. Item classes and base types

### 2.1 Weapons
- Martial: one-hand maces, flails, spears (can be thrown/melee with Spear skills), quarterstaves (2H, Monk), bows (2H), crossbows (2H), talismans (2H, Druid), two-hand maces [V for classes; hand counts partly B].
- Caster: wands (1H), sceptres (1H, main or off-hand; cannot dual two sceptres [V]), staves (2H, caster, do not attack with them [V]).
- Hand-count conflict: poe2wiki summary has bows/crossbows/quarterstaves/talismans 2H; Game8 table lists bows as 1H (likely an error) [C].
- Item level for top tiers: 82 for armour/boots/martial weapons/jewellery, 81 for caster weapons [V Conquest Capped; Rankedboost says most gear reaches all tiers at 82].
- Weapon crit comes from the weapon base, not gems (for attacks) [V, community].

Spear bases (partial, from Mobalytics/poe2wiki search snippets; patch of data uncertain) [C]:
| Base | Lvl req | Implicit | Notes |
|---|---|---|---|
| Hunting Spear | 10 | 15-25% chance to Maim on Hit | phys 10-17 |
| Barbed Spear / Runeforged Barbed | ~55 | Bleeding you inflict deals damage 10-20% faster | |
| Spiked Spear | 77 | Bleed faster 10-20% | 50 Str / 127 Dex |
| War Spear | ? | 25-35% increased Projectile Speed with this weapon | |
| Massive Spear / Jagged Spear | ? | 25% increased Melee Strike Range | |
| Striking Spear / Runeforged Winged | ? | 100% of base phys converted to Lightning (hidden) | |
| Crossblade Spear | ? | conflict: "Prevent +3-7% of damage previously deflected" (poe2wiki, 0.3.0c) vs projectile speed (Mobalytics) | verify |
Other weapon implicit examples (1.0 era, partial): Obliterator Bow and Artillery Bow have Bow Rain skill bonuses; Jade Talisman no implicit [V]. Older (pre-1.0, likely outdated): Long Quarterstaff +range, Tense Crossbow bolt speed, Cultist Bow chaos conversion [V, outdated].
Full per-base tables: poe2db and poe2wiki (not retrieved).
Sources: https://mobalytics.gg/poe-2/database/spears , https://poe2db.tw/Spears , https://www.poe2wiki.net/wiki/Spiked_Spear , https://www.poe2wiki.net/wiki/Crossblade_Spear , https://www.poe2wiki.net/wiki/Weapon , https://raiddex.com/en/path-of-exile-2/guides/weapon-types , https://metabot.gg/en/path-of-exile-2/base-items

### 2.2 Armour
- Defence archetypes by attribute: Str = Armour, Dex = Evasion, Int = Energy Shield, plus hybrids (AR/EV, AR/ES, EV/ES) [B].
- Slots: helmet, body armour, gloves, boots, shield/buckler/focus (off-hand), belt (also sets charm slots [V]).
- Example endgame bases [V, Conquest Capped/Rankedboost]: Vile Robe (ES, lvl 65, 171 base ES, highest-ES Int chest); Assassin Garb (lvl 73, 285 EV / 87 ES); Austere Garb (lvl 80, 248 EV / 76 ES); Sleek Jacket (lvl 65, 285 EV/87 ES); Grinning Mask, Secured Wraps, Daggerfoot Shoes (lvl 80).
- Notable chest implicits [V]: Falconer's Jacket (5% increased Movement Speed), Conjurer Mantle (+20-30 Spirit), Sacrificial Regalia (+1 to level of corrupted skill gems).
- Conquest Capped's "jewellery" table listed body armours (Thane Mail, Seastorm Mantle) - likely mislabelled [C].
- Buy ilvl 82, 3-socket (rune socket) bases so they can roll T1 resistances (+41-45%) [V, guides-factory].
- Sources: https://conquestcapped.com/guides/path-of-exile-2/item-bases/ , https://rankedboost.com/path-of-exile-2/crafting/ , https://guides-factory.com/guides/poe2-body-armour-crafting-guide , https://mobalytics.gg/poe-2/database/armours

### 2.3 Jewellery (rings, amulets, belts)
- Rings (2 slots), amulet, belt. Belt bases at lvl 65 (Abyssal) and 82 (Conqueror) per Rankedboost [V, unclear]. Added in 1.0.1: Enriched Crimson/Bloodstone Amulet [V].
- Implicit tables for rings/amulets/belts: NOT retrieved [?]. Well-known examples from background [B]: Stellar Amulet (attributes), Ruby/Sapphire/Topaz rings (resistance), Lazuli/Gold ring etc, Utility belt/Heavy belt (strength / flask & charm slots). Verify on poe2db.
- Amulets can be anointed (Delirium/Anoint mechanic; 1.0 status unverified) [?].

### 2.4 Flasks and charms
- Flasks are manual, never consumed; charges refill on killing monsters. Start with 1 life + 1 mana flask slot. Upgrade by base type (Transmute etc. to magic/rare) [V, allthings.how/esports.gg].
- Charms are automatic, trigger on a condition (stunned, frozen, hit by fire etc.) and spend charges. Belt determines charm slots [V].
- Uniques: 12 unique charms, 7 unique flasks as of 1.0.1 [V, leprestore - single source].
- Sources: https://allthings.how/path-of-exile-2-flasks-and-charms/ , https://mobalytics.gg/poe-2/guides/charms , https://mobalytics.gg/poe-2/guides/flasks , https://conquestcapped.com/guides/path-of-exile-2/charms-flasks/ , https://mobalytics.gg/poe-2/unique-flasks-and-charms

### 2.5 Jewels, relics, runes
- Jewels: socket into passive-tree jewel sockets; rare/magic jewels with mods, plus uniques (e.g. Voices-type chase jewels [V, name only]). Timeless/Time-Lost jewels [B, unverified]. Details [?].
- Relics: Sanctum relics (Sanctum league-mechanic items) - NO source retrieved; [?]. Do not rely on any claim here.
- Runes/soul cores/idols: rune sockets on gear (since "3-socket bases" referenced); Bat Idol obtainable in Hunting Grounds (1.0.1) [V]. Details on idols/soul cores [?].
- Corruption: Vaal Orb / corrupted gems (+1 corrupted skill gem implicit on Sacrificial Regalia [V]).

## 3. Reading and evaluating an item
- Rarity: Normal / Magic (1 prefix + 1 suffix max) / Rare (up to 3 prefix + 3 suffix) / Unique [B].
- Open affixes matter for crafting: an item with open prefix/suffix can take Exalted-orb/essence/Omen craft; full affixes means mod-only value [B].
- Tiers: lower tier number = better; item level gates tiers (ilvl 82 unlocks all on most gear) [V].
- Local vs global: local mods (on weapon: phys %, attack speed, flat phys/ele) change the weapon's own numbers/dps and are shown in the tooltip; global mods stack on character [B].
- Hybrid mods: single affix giving two stats (e.g. ES + % ES, armour + evasion, phys % + accuracy). Efficient on slot count but rarely worth premium vs two clean T1 mods; value depends on what other mod would otherwise occupy those slots [B].
- Weapon DPS (community formula, unofficial) [V/C]:
  - Avg dmg = (min+max)/2 per damage type; pDPS = avg phys x APS; eDPS = sum(avg flat elemental) x APS; total = pDPS + eDPS (+ chaos).
  - APS = base APS x (1 + local IAS%) (global speed excluded when comparing weapons).
  - Local phys % raises phys only; flat added phys applies before the % (so % and flat multiply).
  - Elemental damage does NOT benefit from local phys %. Conversion/ added-damage ordering is disputed among third-party sources [C]; PoE2 has no "double dipping" per one Steam post.
  - Compare weapons by pDPS/eDPS, then check crit chance (base) and rune sockets. Tools: PoE2 calculators (rankedboost, chrisdfennell.github.io/poe2dps) [V].
- Defence evaluation: compare total of base + local flat + local %; resistances (cap 75%) and Spirit/life are top priority on rares [B].
- Sources: https://rankedboost.com/path-of-exile-2/calculator/weapon-dps/ , https://chrisdfennell.github.io/poe2dps , https://steamcommunity.com/app/2694490/discussions/0/599642275953322629 , https://conquestcapped.com/guides/path-of-exile-2/weapon-crafting/ , https://conquestcapped.com/guides/path-of-exile-2/crafting/

## 4. Price checking
1. Official trade site (pathofexile.com/trade2) - search by base/stat filters, sort by price, set status "Instant Buyout and In Person" or in-person [B, URL form unverified].
2. Copy item (Ctrl+C in game), paste into trade site search bar; remove irrelevant mods, set min values ~ 80-90% of rolls [B].
3. Add filters: ilvl, corrupted, sockets, min tier; look at 5-10 cheapest listings; ignore price fixers [B].
4. Overlays/tools: Exiled Exchange 2 / Awakened PoE Trade (PoE2 versions) [B, unverified].
5. Maxroll: price-checking every item is inefficient; dump tabbing is better (list a whole tab at one price) [V].
6. Currency: use Currency Exchange ratios instead of the trade site [V].
- Sources: https://maxroll.gg/poe2/resources/currency-guide , https://twinfinite.net/?p=1131569 , https://primagames.com/tips/how-to-buy-sell-and-trade-with-other-players-in-path-of-exile-2 , https://dving.net/guides/path-of-exile-2-guides/trading-guide

## 5. Official trade site and Currency Exchange
- Trade site: items listed from public premium/Merchant's tabs; whisper or instant-buyout flow; seller must be online for in-person; Merchant's Tab buyouts pay gold fee on buyer side, seller pays none [V, allthings.how snippet; single source].
- Currency Exchange: NPC Ange, Kingsmarch, unlocked in Act 4 [V]. Choose "I Want" / "I Have", compare vs Market Ratio, Place Order. Orders are listed in order book and fill when matched [V].
- Gold fee [C]: One guide says fee is per item RECEIVED and independent of count of other items: ~120 gold per Exalted, 160 per Chaos, 800 per Divine; example 91 Exalted = 10,920 gold (consistent). Others say fee scales with quantity and rarity. Cancelling forfeits the fee (one source). Check Place Order screen.
- Gold fee at the Currency Exchange is NOT confirmed against poe2db/official [?].
- Sources: https://allthings.how/path-of-exile-2-currency-exchange/ , https://musabots.com/blog/poe2-currency-exchange , https://pathofexile2hub.wiki/guides/trade/ , https://conquestcapped.com/guides/path-of-exile-2/currency-flipping/ , https://vgtimes.com/guides/177726-path-of-exile-2-1.0-trading-guide-how-to-buy-sell-and-price-items.html

## 6. Gold economy
- Gold sources: drops on monsters, items converted to gold, selling to vendors; non-tradable [V].
- Sinks: Currency Exchange fees, NPC purchases, passive respec (poe2db respec value: 15 at lvl 1, 10,129 at lvl 100; ascendancy respec 5x; attribute re-selection 0.5x - from a gold-seller citing poe2db) [C].
- Whether 1.0 changed gold drop rates / vendor values: unknown [?].
- Sources: https://mobalytics.gg/poe-2/guides/gold-explained , https://www.poe2wiki.net/wiki/Gold , https://leprestore.com/guides/poe-2/poe-2-gold-fast-1-0/ , https://dving.net/guides/path-of-exile-2-guides/gold

## 7. Vendor / salvage / regrading
- PoE2 has no PoE1-style vendor recipes (chromatic, 40% gem, etc.) per one source; PoE1 recipes pages in search results do not apply [V/C].
- Salvage Bench: salvage quality weapons/armour for Armourer's Scraps or Blacksmith's Whetstones; socketed items give Artificer's Shards (10 -> Artificer's Orb, adds sockets); Arcanist's Etcher is quality for caster gear [V].
- Gambling: town gambler available [V].
- "Regrading" (upgrading rarity/tier of items, e.g. combining Transmute/Aug/Regal etc.): not found in sources [?]. Basic currency chain [B]: Transmutation (Normal->Magic), Augmentation (add mod), Regal (Magic->Rare), Exalted (add rare mod), Chaos (reroll one mod), Divine (reroll values), Vaal (corrupt), Annulment (remove mod). Verify in 1.0 (Chaos behaviour changed in early access).
- Sources: https://www.videogamer.com/guides/path-of-exile-2-how-to-use-salvage-bench , https://maxroll.gg/poe2/resources/path-of-exile-2-crafting-overview , https://conquestcapped.com/guides/path-of-exile-2/crafting/

## 8. Uniques worth knowing
Sources are mostly pre-1.0; Maxroll leveling page dated 24 Dec 2024 [V]. Verify on poe2db.
- Leveling: Wanderlust (boots, movement speed; Maxroll's #1 leveling unique) [V]. Others commonly cited [B/unverified]: Ghostmarch, Sekhema's Resolve etc. - not confirmed this session.
- Endgame/1.0 named: Atziri's Disdain (Lich w/ Eternal Life), Ingenuity (belt), Ashcaller, Siegebreaker, Windripper, Voices (jewel) [V, name-mentions; ranking unverified].
- Useful 1.0 lists to open: Maxroll "best uniques to chance" (1.0), Rankedboost leveling uniques 1.0, leprestore best uniques 1.0 [V, not read].
- Sources: https://maxroll.gg/poe2/meta/the-best-leveling-uniques , https://rankedboost.com/path-of-exile-2/uniques/leveling/ , https://leprestore.com/guides/poe-2/poe-2-best-unique-items-1-0/ , https://mobalytics.gg/poe-2/unique-spears

## 9. Loot filters
- Official in-game filter support; select under Options > Game > Item Filter dropdown [V].
- Easiest: on pathofexile.com filter ladder, set game to PoE2, "Follow" NeverSink filter (pick strictness e.g. "2-Semi-Strict"), restart game, choose in dropdown; followed filters auto-update [V].
- Manual: download from NeverSink GitHub / FilterBlade, drop .filter file into the filter folder (open via Options > Game), select [V]. FilterBlade "Sync" uploads once; re-sync after patches [V].
- Strictness: Regular/Soft -> Semi-Strict (recommended for new chars) -> Strict -> Very Strict -> Uber [V partially; exact level names B].
- Alternatives: FilterBlade customisation, community filters on the ladder [V].
- Sources: https://www.pathofexile.com/forum/view-thread/3693141 , https://maxroll.gg/poe2/news/filterblade-launch-for-path-of-exile-2 , https://maxroll.gg/poe2/news/loot-filter-support-for-path-of-exile-2 , https://www.poe-vault.com/poe2/news/path-of-exile-2-loot-filters-in-1-0-how-to-set-one-up-and-what-changed , https://games.gg/path-of-exile-2/guides/path-of-exile-2-loot-filter-how-to-get-one-1-0/ , https://www.oneesports.gg/gaming/how-to-add-loot-filter-in-path-of-exile-2/

## 10. Stash organisation
- Regular tabs cannot be public; need Premium/specialty tabs to list items [V].
- Recommended order: Currency tab (75 pts, if mapping) -> Merchant's Tab (40, for selling) -> Map tab (150) [V, early access prices; check shop; may have changed - GGG discounts tabs after big releases].
- Use folders to group sale tabs; separate tabs per price tier [V].
- Suggested layout [B]: currency; fragments/waystones; gear-to-sell (priced); crafting bases; uniques; consumables/runes.
- Sources: https://maxroll.gg/poe2/resources/stash-tab-guide , https://mobalytics.gg/poe-2/guides/stash-tabs , https://primagames.com/tips/how-to-buy-sell-and-trade-with-other-players-in-path-of-exile-2

## 11. Sell vs keep
- Keep: currency you'll use soon (rebuying costs gold on Exchange), good crafting bases (ilvl 82, 3 sockets), upgrades/ resistances for current build [V/B].
- Sell: magic/normal items only for gold; stackable fragments in bulk; rare gear with high-tier mods via trade; surplus currency via Currency Exchange [V].
- Dump-tab pricing instead of individual price checks for low-value stuff [V].
- Salvage unwanted gear for scraps/whetstones/artificer shards [V].

## 12. Biggest gaps
- No direct poe2db/poe2wiki access (WebFetch blocked): full base/implicit tables, jewellery implicits, rune/soul core/idol details, relic/Sanctum items, unique item stat details, current 1.0 gold fee values.
- Trade site URL/filter specifics and listing limits unverified.
- Regrading recipes not found; vendor recipe status only from one source.
- Many cited guides are pre-1.0 or gold-selling sites.
