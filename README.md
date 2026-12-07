# Varyk's Kryszard and Roofoo S14 Fusion

A Project Diablo 2 Season 14 loot filter. It is [Kryszard's PD2 Loot Filter](https://github.com/Kryszard-POD/Kryszard-s-PD2-Loot-Filter) (design, styling and filter levels), updated for Season 14, with the Holy Grail tracking from [Roofoo's filter](https://github.com/RoofooEvazan/Roofoo-s-PD2-Loot-Filter) added and the strict levels reworked for endgame.

All credit for the original filters goes to Kryszard and Roofoo.

## Filter levels
0 Show All, 1 Hide Just Trash, 2 More Notify, 3 More Notify w/o Potions, 4 Recommended, 5 Recommended w/o Potions, 6 Strict, 7 Strict w/o Large Charms, 8 Max-Strictness

## Holy Grail alerts
- Unidentified uniques and set items you have not discovered yet get a purple `[GRAIL]` tag, a large minimap border, a star pattern and Roofoo's grail sound.
- Rings, amulets and other bases that can roll several uniques keep saying GRAIL until you have found every possible one.
- Kryszard's GG and Uber items keep their own big display and get the `[GRAIL]` tag added.
- Items you have already found go back to Kryszard's normal display and sounds.

## Strict and Max-Strictness
These rules only apply at character level 70 and up. Below that, every level works as in Kryszard's filter, so leveling characters still see useful rares. Items in your inventory, stash or cube are never hidden.

**Recommended (4) and up**
- Magic class items only show for your own class: claws, pelts, barb helms, paladin shields, necro wands and heads, sorc orbs, and Amazon weapons and quivers.

**Strict (6 and 7)**
- Level 6 hides health and mana potions (full and 35% rejuvenation potions still show) and flawless gems and flawless skulls.
- Level 7 also hides magic Large Charms.
- All rare armor, helms, gloves, boots, belts, rings, amulets, circlets and jewels show, except ethereal ones.
- Regular rare shields: only Monarch, Aegis and Ward (the bases that can roll 4 sockets).
- Rare paladin shields and rare druid pelts are hidden for every class, including paladins and druids (the uniques are better in those slots).
- Magic weapons, armor, quivers, rings, amulets and circlets are hidden, including crafting bases. Magic jewels and charms still show as in Kryszard's filter.
- Ethereal rares that are not weapons are hidden.
- Arrows and quivers only show for Amazons.
- Rare class items show at item level 70 and up. Your own class gets a minimap pin. Other classes still see rare barb helms and War Fist claws, without a pin; all other off-class items are hidden.
- Claws: only the War Fist look (Hatchet Hands, Fascia, War Fist).
- Rare staves: sorceress only.
- Rare weapons: only these lines (all difficulties, since bases can be upgraded). Ethereal ones get a minimap pin.
  - One-handers: War Axe, Flail, War Hammer and Morning Star (Jagged Star, Devil Star) lines (the Crystal Sword line still counts on Recommended for white bases, but rares are hidden on Strict and up)
  - Bows: Long Bow, Long Battle Bow, Short Battle Bow (Short Siege Bow, Diamond Bow) and Long War Bow lines, plus Reflex, Ceremonial and Grand Matron Bows (Amazon bows, but shown for every class at every filter level; Amazons also get a pin on Strict and Max at item level 70+)
  - Crossbows: Heavy Crossbow and Repeating Crossbow lines
  - Two-handed swords: Giant Sword, Bastard Sword, Flamberge and Great Sword lines
  - Mauls: Maul and Great Maul lines
  - Polearms and spears: Pike line only
  - Two-handed axes: Battle Axe, Great Axe and Giant Axe lines
  - Javelins: Throwing Spear and Glaive lines
  - Daggers, throwing knives and throwing axes are hidden for every class.

**Bases (white and grey items)**
- Recommended (4 and 5): only good bases, no plain ones.
  - Elite body armor with enhanced defense.
  - Elite helms that can roll 3 sockets, with enhanced defense (0 or 3 sockets).
  - Monarch, Aegis and Ward with enhanced defense.
  - Paladin shields with 28+ all resist.
  - Weapons from the rare weapon lines with 15%+ enhanced damage.
  - Ethereal merc bases (Thresher, Giant Thresher, Cryptic Axe, War Pike and so on), plain is fine.
  - White items with class skills.
- Strict (6 and 7): only sellable bases.
  - Ethereal elite body armor with enhanced defense, 0 or 4 sockets.
  - Any body armor with 20%+ enhanced defense and 3 or 4 sockets.
  - Demonhead and Bone Visage with 15%+ enhanced defense, 0 or 3 sockets.
  - Paladin shields with 28+ all resist and enhanced defense, 0 or 4 sockets.
- Max-Strictness (8): only ethereal Sacred Armor with enhanced defense, 0 or 4 sockets.

**Max-Strictness (8)**
- Same as Strict, except:
  - Physical rare weapons only show if ethereal. Bows and crossbows can't be ethereal, so the chosen bow and crossbow bases still show. Ethereal War Fist claws show for every class.
  - Sorceress orbs and staves are caster weapons, so they show as on Strict.
  - Other classes' rare barb helms and War Fists are hidden.

## Other additions
- **Season 14:** new maps (The Poisoned Well, The Fortress of Aranoch, The Descent from Mount Arreat), new town areas, new uniques (Spectral Plate, Warriv's Warder) and new runewords (Madness, Finesse, Deception, Jealousy).
- **Map tooltips:** monster immunities checked against the PD2 wiki for all tier 1 to 3 maps, including Kyovashad's new fire, lightning and magic immunes.
- **Boots:** identified boots show their total resist (for example "95R") and a Dual, Tri or Quad Res line, from Roofoo's filter.
- **Sounds:** Uber Ancients sigils play the "Over here!" sound. Lilith's Mirror, the Vial of Lightsong, the Skeleton Key and the Horadric Navigator share the Blood Raven thunder crash.
- **Potential recolors:** unidentified uniques that can drop as a 5th Anniversary or Season 14 Special Edition skin get a gray `(recolor?)` tag. The filter can't see the skin itself, so it means "check this one." Earth Shifter shares its base with The Cranium Basher, so both get the tag.
- **Unique tweaks:** Mithril Point and Bramble Mitts uniques are toned down (no sound, 1 asterisk). The new Warriv's Warder and Spectral Plate uniques get the short hammer-on-anvil sound and 3 asterisks. Witchwild String gets 1 asterisk like Endlesshail. Sigon's Guard (set Tower Shield) and Steelclash (unique Kite Shield) get 1 asterisk as +2 skill prebuff shield bases once slammed with +1 skill.
