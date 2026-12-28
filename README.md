# Varyk's Kryszard and Roofoo S14 Fusion

A Project Diablo 2 Season 14 loot filter. It is [Kryszard's PD2 Loot Filter](https://github.com/Kryszard-POD/Kryszard-s-PD2-Loot-Filter) (design, styling and filter levels), updated for Season 14, with the Holy Grail tracking from [Roofoo's filter](https://github.com/RoofooEvazan/Roofoo-s-PD2-Loot-Filter) added and the strict levels reworked for endgame.

All credit for the original filters goes to Kryszard and Roofoo.

## Filter levels
0 Show All, 1 Hide Just Trash, 2 More Notify, 3 More Notify w/o Potions, 4 Recommended, 5 Recommended w/o Potions, 6 Strict, 7 Stricter, 8 Max-Strictness

## Holy Grail alerts
- Unidentified uniques and set items you have not discovered yet get a purple `[GRAIL]` tag, a large minimap border, a star pattern and Roofoo's grail sound.
- Rings, amulets and other bases that can roll several uniques keep saying GRAIL until you have found every possible one.
- Kryszard's GG and Uber items keep their own big display and get the `[GRAIL]` tag added.
- Items you have already found go back to Kryszard's normal display and sounds.

## Strict, Stricter and Max-Strictness
Socket counts like "0 or 3 sockets" mean the item has no sockets yet but can roll that many, or already has exactly that many.

These rules only apply at character level 70 and up. Below that, every level works as in Kryszard's filter, so leveling characters still see useful rares. Items in your inventory, stash or cube are never hidden.

**Recommended (4) and up**
- Magic class items only show for your own class: claws, pelts, barb helms, paladin shields, necro wands and heads, sorc orbs, and Amazon weapons and quivers.

**Strict (6)**
- Hides health and mana potions (full and 35% rejuvenation potions still show) and flawless gems and flawless skulls.
- All rare armor, helms, gloves, boots, belts, rings, amulets, circlets and jewels show, except ethereal ones.
- Regular rare shields: only Monarch, Aegis and Ward (the bases that can roll 4 sockets).
- Magic weapons, armor, quivers, rings, amulets and circlets are hidden. Magic jewels and charms still show as in Kryszard's filter.
- Crafting bases: ethereal magic weapons from the Maul, Great Maul, War Hammer, Morning Star, Pike, Balanced Axe (Winged Axe, the Lacerator base), Glaive, Short Spear, Javelin, Throwing Spear, Great Sword (Colossus Blade), Flamberge (Colossus Sword), Giant Sword (Balrog Blade) and Long Sword (Cryptic Sword) lines, item level 70+. Every tier shows, since bases can be upgraded after crafting.
- Ethereal rares that are not weapons are hidden.
- Arrows and quivers only show for Amazons.
- Rare class items show at item level 70 and up. Your own class gets a minimap pin.
  - Rare druid pelts and paladin shields: your own class only (rares can roll more skills than the best uniques).
  - Other classes still see rare barb helms and War Fist claws, without a pin; all other off-class items are hidden.
  - Claws: only the War Fist look (Hatchet Hands, Fascia, War Fist).
  - Rare staves: sorceress only.
  - Amazon weapons, including the Stag Bow, Ashwood Bow and Matriarchal Bow line: Amazons only. Reflex, Ceremonial and Grand Matron Bows show for every class at every filter level.
- Rare weapons: only these lines (all difficulties, since bases can be upgraded). Ethereal ones get a minimap pin.
  - One-handers: War Axe, Flail, War Hammer and Morning Star (Jagged Star, Devil Star) lines. Crystal Sword line for paladins only.
  - Bows: Long Bow, Long Battle Bow, Short Battle Bow (Short Siege Bow, Diamond Bow) and Long War Bow lines
  - Crossbows: Heavy Crossbow and Repeating Crossbow lines
  - Two-handed swords: Giant Sword, Bastard Sword, Flamberge and Great Sword lines
  - Mauls: Maul and Great Maul lines
  - Polearms and spears: Pike line only
  - Two-handed axes: Battle Axe, Great Axe and Giant Axe lines
  - Javelins: Throwing Spear, Glaive and Short Spear lines. Javelin line: ethereal only.
  - Throwing axes: Balanced Axe line (Hurlbat, Winged Axe), ethereal only.
  - Daggers and throwing knives are hidden for every class.

**Stricter (7)**
- Same as Strict, plus it hides:
  - Small (35%) rejuvenation potions. Full rejuvs still show on every level
  - Magic Large Charms
  - Ethereal magic crafting bases from the Balanced Axe, Javelin, Throwing Spear, Flamberge, Giant Sword and Long Sword lines. Stricter keeps a shorter crafting list: Glaive, Short Spear, Maul, Great Maul, Pike, Great Axe (Champion Axe), Giant Axe (Glorious Axe), Great Sword (Colossus Blade), War Hammer, Hatchet Hands (War Fist, Assassins only), Morning Star and War Axe (Berserker Axe) lines, every tier, item level 70+
  - Ethereal merc weapon bases
  - Rare druid pelts and paladin shields, even for your own class
  - Unique armor and weapons with no asterisks (new grail finds and items with the (recolor?) tag still show)
  - Kuko Shakaku (unique Cedar Bow), even though it gets 1 asterisk on Strict

**Max-Strictness (8)**
- Same as Stricter, except:
  - Physical rare weapons only show if ethereal. Sorceress orbs and staves are caster weapons, so they show as on Strict.
  - Bows and crossbows: only rare Diamond Bows and Colossus Crossbows, for Amazons only, plus the Amazon bows. Non-Amazons see no rare bows.
  - Other classes' rare barb helms and War Fists are hidden. Ethereal War Fist claws show for every class.
  - The gold cutoff is 5,000 (3,000 on Strict and Stricter).

**Class skill and special bases (white items), on Strict, Stricter and Max (6, 7 and 8).** Only these show; every other white class-skill item is hidden.
- Amazon bows: elite (Matriarchal Bow, Grand Matron Bow) with +3 Bow and Crossbow skills and 15%+ enhanced damage, 0, 4 or 5 sockets.
- Amazon javelins: Matriarchal Javelins (ethereal or not) with +3 Javelin and Spear skills and 15%+ enhanced damage, 0 or 3 sockets.
- Chaos: War Fist with +3 Claw Mastery, 0 or 3 sockets.
- Plague and Venom: Feral Claws line with +3 Blade Sentinel or +3 Cobra Strike, 0 or 3 sockets.
- Plague and Venom for Poison Strike necros: any non-ethereal dagger with +3 Poison Strike, 0 or 3 sockets (the one exception to hidden daggers).
- Scepters: CTA with any Holy Shield, 0 or 5 sockets. Beast (merc): +3 Holy Shock, Prayer or Cleansing, 0 or 5 sockets.
- Staves (elite): Infinity with Lightning Mastery plus +3 Nova, Charged Bolt or Chain Lightning, 0 or 4 sockets. Top Infinity rolls (+3 Lightning Mastery plus +2 or more of those spells) get 3 asterisks. Obsession with Cold Mastery plus +3 Blizzard or Fire Mastery plus +3 Hydra, 0 or 6 sockets. CTA with +3 Shiver Armor, 0 or 5 sockets.
- Charsi imbue bases: plain Tiara, Diadem and Phase Blade (normal quality, not ethereal, no sockets).
- Hidden: Amazon spears and pikes, barb helms, druid pelts and clubs, necro heads, wands, sorc orbs, and any class-skill item not listed above.

**Bases (white and grey items)**
- Recommended (4 and 5): only good bases, no plain ones.
  - Elite body armor with enhanced defense.
  - Elite helms that can roll 3 sockets, with enhanced defense (0 or 3 sockets).
  - Monarch, Aegis and Ward with enhanced defense.
  - Paladin shields with 28+ all resist.
  - Weapons from the rare weapon lines with 15%+ enhanced damage.
  - Ethereal merc bases (Thresher, Giant Thresher, Cryptic Axe, War Pike and so on), plain is fine.
  - White items with class skills.
- Strict and Stricter (6 and 7): sellable and runeword bases.
  - Ethereal elite body armor with enhanced defense, 0 or 4 sockets.
  - Elite body armor with 18%+ enhanced defense and 3 or 4 sockets.
  - Non-elite body armor with 0, 3 or 4 sockets: 18%+ enhanced defense on Strict, 20%+ on Stricter.
  - Mage Plate with enhanced defense, 0 or 3 sockets.
  - Demonhead, Bone Visage and Corona with 15%+ enhanced defense, 0 or 3 sockets.
  - Paladin shields with 28+ all resist and enhanced defense, 0 or 4 sockets.
  - Ethereal elite paladin shields (Exile, Shattered Wall) with 15+ all resist and enhanced defense, 0 or 4 sockets.
  - Merc runeword bases with 18%+ enhanced damage:
    - Rapture and Asylum: elite two-handers that can roll 6 sockets, except axes and Amazon spears and pikes, with 0 or 6 sockets.
    - Mist: elite bows and crossbows that can roll 5+ sockets, with 0 or 5 sockets.
    - Madness, Faith and Wrath: elite weapons that can roll 4+ sockets (except Highland Blade and Amazon spears and pikes), with 0 or 4 sockets. Amazon bows still count, since Act 1 mercs can use them.
  - Strict (6) only: ethereal merc weapon bases with 15%+ enhanced damage.
- Max-Strictness (8):
  - Ethereal Sacred Armor with enhanced defense, 0 or 4 sockets.
  - Ethereal elite paladin shields with 25+ all resist and enhanced defense, 0 or 4 sockets.
  - Merc runeword bases as above, ethereal only (bow and crossbow bases still show).

## Set strictness
Applies at character level 70 and up. New grail finds always show, and set amulets and rings always show since their bases are shared between sets.

**Hidden on Strict (6) and up:** Civerb's, Hsarus', Cleglaw's, Iratha's (coil and belt only; the gloves and amulet still show), Isenhart's, Vidala's, Milabrega's, Cathan's, Tancred's (Hobnails still show), Sigon's (the shield still shows), Infernal, Berserker's, Death's (the belt still shows), Angelic, Arctic, Arcanna's, Aldur's (the helm still shows), Orphan's Call (Wihtstan's and Wilhelm's; Guillaume's and Magnus' still show), Hwanin's (the belt shows on 6 only), non-ethereal Bul-Kathos'.

**Also hidden on Stricter (7) and up:** Hwanin's belt, M'avina's, Disciple (Laying of Hands and Rite of Passage still show), Heaven's Brethren mace and armor (Ondal's and Taebaek's still show), Sazabi's, Naj's Puzzler, Sander's gloves and wand.

**Also hidden on Max-Strictness (8):** Natalya's, Immortal King, Tal Rasha's.

**Always shown:** Griswold's, Trang-Oul's, Cow King's, ethereal Bul-Kathos', and the pieces noted above.

Shared bases mean a few small overlaps: Hsarus' belt shows on 6 (same base as Hwanin's), Arctic Mitts show (same base as Iratha's Cuff), Sander's cap hides from 6 (same base as Infernal Cranium) and Sander's boots always show (same base as Cow King's Hoofs).

## Other additions
- **Season 14:** new maps (The Poisoned Well, The Fortress of Aranoch, The Descent from Mount Arreat), new town areas, new uniques (Spectral Plate, Warriv's Warder) and new runewords (Madness, Finesse, Deception, Jealousy).
- **Map tooltips:** monster immunities checked against the PD2 wiki for all tier 1 to 3 maps, including Kyovashad's new fire, lightning and magic immunes.
- **Boots:** identified boots show their total resist (for example "95R") and a Dual, Tri or Quad Res line, from Roofoo's filter.
- **Sounds:** Uber Ancients sigils play the "Over here!" sound. Lilith's Mirror, the Vial of Lightsong, the Skeleton Key and the Horadric Navigator share the Blood Raven thunder crash.
- **Potential recolors:** unidentified uniques that can drop as a 5th Anniversary or Season 14 Special Edition skin get a gray `(recolor?)` tag. The filter can't see the skin itself, so it means "check this one." Earth Shifter shares its base with The Cranium Basher, so both get the tag.
- **Unique and set tweaks** (by base name, since that's what shows on the ground; see Filter_Asterisk_List.txt for the full list):
  - No asterisks: Hawk Helm, Hurlbat, Mithril Point, Mummified Trophy (Kalan's Legacy), Bone Knife, Fanged Knife, Greater Talons, Luna, Mancatcher, Martel de Fer (non-ethereal), Tigulated Mail, Tomahawk (non-ethereal), War Spike, Matriarchal Pike, Ballista, Decapitator, Ghost Glaive, Yari, Boots (Hotspur), Heirophant Trophy (Homunculus), Ceremonial Javelin (Titan's Revenge) and Zakarum Shield (Dragonscale). Ballista and Decapitator still get the (recolor?) tag.
  - 1 asterisk, no sound: Archon Plate (non-ethereal), Ghost Spear (Uldyssian's Awakening, incl. ethereal), Great Hauberk (Spectral Plate), Heater (Warriv's Warder), Runic Talons, Bloodlord Skull, Fury Visor, Lich Wand, Ogre Maul (Windhammer, incl. ethereal), Grim Helm (Vampire Gaze), Siege Crossbow, Succubus Skull, Tomb Wand, ethereal Tomahawk, Winged Harpoon, ethereal Martel de Fer, Large Siege Bow (Cliffkiller), Gothic Bow (Goldstrike Arch), Bramble Mitts, Blade Bow, Colossus Voulge (non-ethereal), Demon Heart, Ghost Wand, Giant Conch, Hellspawn Skull, Hyperion, Swirling Crystal, Kite Shield (Steelclash), Short Siege Bow, Chain Boots (Treads of Cthon), Scarabshell Boots, Matriarchal Javelin, plus these that had no display before: Leather Gloves (Hand of Broc), Heavy Gloves (Bloodfist), Light Belt (Snakecord), Full Plate Mail (Goldskin), Great Sword (The Patriarch), Flamberge (Ripsaw), War Hat (Peasant Crown), Demonhide Boots (Infernostride), Gauntlets (Frostburn), Gothic Plate (Rattlecage), Sharkskin Gloves (Gravepalm), Linked Mail (Spirit Forge), Heavy Bracers (Ghoulhide), Grand Crown (Crown of Thieves), Chaos Armor (Black Hades), Balrog Blade (Flamebellow), Demon Crossbow (Gut Siphon), non-ethereal Winged Knife (Warshrike; ethereal stays at 3), Blood Spirit (Cerebus' Bite), Heavy Belt (Goldwrap), Cedar Bow (Kuko Shakaku) and Sallet (Rockstopper).
  - 3 asterisks with the short hammer sound: Legend Spike (Ghostflame), War Fist (Whispering Mirage), Battle Gauntlets, Matriarchal Spear, Rune Staff (Skull Collector), Ward Bow (Widowmaker), Hydra Bow (Windforce), Divine Scepter (Hand of Blessed Light), Seraph Rod (Akarat's Devotion) and ethereal Colossus Voulge.
  - Orange "pick up" display (the top GG tier): ethereal Legendary Mallet (Schaefer's Hammer, Stone Crusher), ethereal Shadow Plate (Steel Carapace), ethereal Champion Sword (Doombringer), Unearthed Wand (Death's Web), Spired Helm (Veil of Steel), Diadem (Griffon's Eye), Sacred Armor (Tyrael's Might), ethereal Archon Plate and ethereal Colossus Girdle (Verdungo's). Other GG uniques keep the green "pick up" display.
  - Down from the 4-asterisk "pick up" display to 3: Crusader Gauntlets, Guardian Crown (Raekor's Virtue), Monarch (Stormshield) and ethereal Colossus Voulge. Up to 4: ethereal Glorious Axe (Executioner's Justice).
  - Sets: Corona, Caduceus and Vortex Shield stay at 3. Lacquered Plate, Sacred Armor, Scissors Suwayyah, ethereal Colossus Blade and Colossus Sword, set rings, Tower Shield (Sigon's), Ornate Plate (Griswold's Heart), Heavy Bracers (Trang-Oul's Claws) and Cantor Trophy (Trang-Oul's Wing) get 1. Set amulets, Diadem (M'avina's) and ethereal Cryptic Sword get none.

## Credits
- Kryszard, for the base filter.
- Roofoo, for the Holy Grail alerts.
- JuxtAPoser, for a huge amount of feedback on strictness, bases, unique tiers and sets. Most of the tuning in this filter came from his notes.
