# HH3 → HH2 backport (branch `hh3-backport`)

This branch adds content from Horus Heresy 3rd edition (from the BSData `horus-heresy-3rd-edition` data) that has **no 2nd edition counterpart** in NRData. Content that 3rd edition only renamed or tweaked was left out (see the end of this file).

Everything added here is hidden unless **Expanded Army List Profiles → 3rd Edition Units** is switched on. That covers the units, the new options on existing units, the Master of Descent consul and the Rites of War. Points, rules and option limits have had a 2nd-edition pass (see below). The new Rites of War and the costs are still unplaytested.

## How the conversion works

* **Weapons.** A weapon that already exists in NRData is linked to its existing 2e entry, so its 2e stats are kept. A new weapon is converted from its 3e profile:
  * Strength and AP map 1:1. A 3e AP2 weapon with Melta, Armourbane or D3+ becomes AP1.
  * Melee weapons: `S` becomes `User`, and `+4`/`+5` becomes `x2` with Specialist Weapon. A negative Initiative modifier becomes Unwieldy.
  * Firepower becomes Heavy/Assault/Pistol/Ordnance X, or Rapid Fire for 24" rifles.
  * 3e special rules map to 2e as follows:
    * Breaching → Breaching
    * Critical Hit → Rending or Murderous Strike
    * Shock/Stun → Concussive
    * Overload → Gets Hot
    * Phage → Fleshbane
    * Suppressive → Pinning
    * Limited (1) → One Shot
    * Precision → Sniper or Precision Strikes
  * Panic, Impact and Aflame have no 2e equivalent and are dropped.
  * Melee D3+ adds Brutal (2). Ranged D4+ adds Sunder.
  * This mapping was calibrated against ~400 weapons that exist in both editions.
* **Models.** Statlines carry over 1:1, because ~75% of shared profiles are identical between editions. Cool, Willpower and Intelligence are dropped. Invulnerable saves are written into the Save characteristic as `X+ / Y++`.
  * Vehicle hull points are scaled by ×0.6, which matches the shared vehicles.
  * Ordinatus profiles use Front = Primary armour and Side/Rear = Primary − 1.
  * 3e light walkers (Sentinels) become 2e Cavalry (Mechanised). New daemons use the 2e `Daemon` unit type.
* **Points.** Across the 189 units that exist in both editions, the HH3 price matches the 2e price closely (median ratio 1.00). So HH3 costs are used as the base, with these adjustments:
  * Solar Auxilia ×1.15 and Word Bearers ×1.1, because those factions' shared units cost more in 2e.
  * Unit costs set against a 2e analogue:
    * Spartan Prometheus Command Tank: 380 (Land Raider Spartan is 350)
    * Krios Venator: 150 (Krios is 125)
    * Ordinatus Sagittar: 900 (between the Aktaeus at 800 and the Ulator at 1075)
    * Adjutorum Sodality: 225
    * Augur Command and Control Squad: 85 (2e Command Squad)
  * New options on existing units are priced against the options next to them:
    * Charonite blade +5, crusher +10, shredder +5
    * Mole mortar +5
    * Mining laser and seismic cannon +10, webber +5, needle rifle +10, heavy industrial weapon +5
    * Heavy chainaxe +5 (was +10; see "Heavy chainaxe" below)
    * Teleport synchroniser +15
    * Neutron wave battery +25
    * New gun carriages: siege mortar 75, heavy quad launcher 95, heavy rocket bombard 85 (the Medusa carriage is 90 and the Earthshaker 65)
* **Rules.** These are linked to existing 2e rules wherever one exists. About 40 unit-specific rules and wargear items had no 2e equivalent. They were rewritten in 2e terms: 3e Tactical Statuses become Pinned/Falling Back, Line becomes Scoring, Damage Mitigation becomes Feel No Pain, Reaction-point costs become Reaction allotment, and so on. The 3e Mechanicum sub-faction traits (Macrotek, Cybernetica) were removed.
* **Option limits.** About 1,750 of the HH3 option modifiers only reference the unit's own models and options, such as "one per five models" or "unlocks when X is taken". These were carried over as 2e modifiers, so the limits still apply. Modifiers that depend on 3e army mechanics (Prime slots, Legion traits, detachment types) were dropped. An option group that only a 3e mechanic unlocked is left open. The Militia Scout Rover's missing minimum was fixed.
* **3e-only mechanics** were stripped. These include Prime Units/Advantages, Gambits, Oaths of Moment, Mutable Tactics, the Shattered Legion armoury, Reclaimed and Forge-crafted weapons, Officer of the Line, Mechanicum/Skitarii sub-factions and the 3e psychic disciplines.
* **Revisions.** Every touched file's `revision` was bumped by 1. No existing line was changed or removed: the diff is insert-only, apart from the revision attribute.

## Added: units (41)

| Catalogue | Units (2e FoC) |
|---|---|
| Legiones Astartes (linked into all 18 Legions, Blackshields and Shattered Legions) | Augur Command and Control Squad (Elites), Veteran Despoiler Squad (Elites), Spartan Prometheus Command Tank (HQ) |
| Blood Angels | Aster Chrone (HQ) |
| World Eaters | Angron Transfigured (Primarch), Lotara Sarrin (HQ), Red Hand Destroyer Mortalis Squad (Elites) |
| Word Bearers | Phraetus Anointed Conclave (Elites) |
| Thousand Sons | Prosperine Sorcerer (HQ) |
| Mechanicum | Echidnax Servo Maniple, Krios Venator, Ordinatus Sagittar (LoW), Castellax Infernus Maniple, Skitarii Battle-Pilgrym Corpus (Troops), Skitarii Battle-Pilgrym Marshal (HQ), Bonepicker Host |
| Solar Auxilia | Exalted Section, Auxilia Combat Technician Section, Veletaris Raider Section |
| Imperialis Militia | IM - All-Terrain Patrol, IM - Militia Scout Rover, IM - Militia Industrial Rig, IM - Sentinel Patrol |
| Custodes | Adjutorum Sodality, Pyrithite Guard Sodality, Ephoroi Venatari Proconsul, Hykanatoi Proconsul-Delegate |
| Daemons of the Ruinstorm | Lord of Change, Keeper of Secrets, Ascendant Lord of Tzeentch/Slaanesh, Herald of Tzeentch/Slaanesh, Horrors, Flamers, Screamers, Daemonettes, Seekers, Fiends, Ruinstorm Daemon Riders |
| Game system (fortifications) | Aegis Defence Line |

## Added: options on existing 2e units

* **Rapier Battery (SA):** Mole mortar as a carrier weapon.
* **Charonite Ogryn Section:** may swap Charonite Claws for a Charonite blade, crusher or shredder.
* **IM Heavy Ordnance Battery:** new Siege Mortar, Heavy Quad Launcher and Heavy Rocket Bombard gun carriages.
* **IM squads with the "one Militia may take" special-weapon option:** mining laser, seismic cannon, webber and needle rifle. **IM sergeants:** heavy industrial weapon.
* **Heavy chainaxe:** see "Heavy chainaxe" below.
* **Saturnine Command Squad and Saturnine Centurion:** Saturnine Teleport Synchroniser.
* **Acastus Knight Porphyrion:** neutron wave battery.
* **New consul, Master of Descent:** in the Legiones Consularis group, 20 pts (draft).

## Added: Rites of War (15, draft)

These are in the game system's *Rites of War* group. They are hidden unless both **Expanded Rites On** and **3rd Edition Units On** are selected, as with Destroyer Company. They are also hidden for Allied Detachments, and the Legion-specific ones need the matching Legion. Each one turns the composition of an HH3 Apex/Auxiliary detachment into 2e-style Effects and Limitations. **The effects are newly written and unplaytested.**

* Legion-specific:
  * Night Lords: Atramentar Hunt
  * Word Bearers: Exalted Conclave
  * Iron Hands: Medusan Vanguard and Spearhead Phalanx
  * World Eaters: Sons of Bodt
  * Salamanders: Immolation Covenant
  * Ultramarines: Primus Demi-Company
  * Thousand Sons: Prosperine Convocation
  * Sons of Horus: Supremacy Cadre
* Removed (13 Dec): Planetfall Speartip, Storm Battery, Veteran Cadre, Maelstrom Sentry Battery, Apothecarion Delegation and Linebreaker Echelon. In 3rd edition these are extra detachments, not Rites of War, and the 2nd edition versions did not fit. They are kept on the `3e-detachment-extras` branch.

## Checked and *not* ported (rename or minor tweak of existing 2e content)

* **Units:**
  * Atramentar Flay-clade (= Atramentar Squad), Veteran Tactical Squad (= Veteran Squad), Dark Fury Squad (= Dark Furies), Invictus Suzerains (= Invictarus), Medusan Immortals.
  * Varagyr, Tech-Thrall (Defence) Covenant (= Tech-thralls / Certus Covenant), Lion El'Johnson, Kharn, Lorgar Aurelian, Little Horus Aximand, Dark Emmissary.
  * Armiger Moirax (= Knight Moirax), Cerastus-prefixed knights, Arquitor Bombard, Pallas Grav-Attack, Kharon Acquisitor.
  * Militia Command/Mounted Command Troop and Utility Hauler (= Cargo-8), Anathema Cadre (Sisters cadres merged).
  * Praetorian Command Squad on jetbikes/outriders (already a 2e Command Squad option).
  * Consul-as-unit variants: Chaplain/Librarian/Herald "in Terminator Armour" / "with Jump Pack" / "Mounted", Iron Father and Warsmith in Artificer Armour, Moritat Mortalis, Castellax Destructor Maniple.
* **Weapons:**
  * Nemesis rifle (= Nemesis bolter), Kalliope rocket mortar, Thunderblast battlecannon, Fellblade/Kratos/Iliastus/Arachnus renames, Titan weapons, Telemon caestus, Kinetic destroyer typo, conversion beamer bands.
  * Paired versions of existing weapons, Forge-crafted weapons (= master-crafted), Reclaimed weapons, and all character signature-weapon renames.
  * Reworked loadouts of existing units (Vultarax, Ursarax, Domitar, Telemon, Corax, Polux, etc.).
* **Detachments:**
  * Hammer of Olympia, Ironfire, Bloodied Claw, Headhunter Leviathal, Terror Assault, Brotherhood of the Phoenix, Reaping Host, Revelation Host, Berserker Cadre, Chogorian Warband, Decapitation Cadre, Siege Gauntlet.
  * The six Dark Angels Wing detachments (= the 2e Hexagrammaton rites), Dreadnought Talon (≈ Fury of the Ancients), Recon Demi-Company (≈ Recon Company), Techmarine Covenant, Primacy Wing (likely the 3e Maru Skara).
* **Whole 3e subsystems, not ported:** Prime Advantages, Gambits, Assets, Cybertheurgic Rites, the reworked psychic disciplines, and the Mechanicum/SA/Militia/Custodes/Knight detachments. 2e has no Rite of War slot for those armies.

## Toggle housekeeping for content already on `main`

* **3rd Edition Units:** Saturnine Dreadnought Talon, and the disintegrator rifle, blaster and heavy disintegrator options on the Veteran Squad. The Veteran Assault Squad is now linked into every Legion (plus Blackshields and Shattered Legions) as an Elites choice, and shows when 3rd Edition Units is on.
* **40k Units:** Onager Dunecrawler Talon, Sydonian Dragoon, Sicarian Infiltrators, Venomcrawler.
* **Liber Panoptica:** Herax Battle-Automata Maniple, Accipiter Pattern-Automata Squadron.
* Toggle defaults are unchanged.

## Known gaps / to-do

* All costs and the 15 Rites of War need playtesting.
* Option groups that only a 3e army mechanic unlocked are unrestricted.
* This branch has not yet been loaded in New Recruit. The repo's CI ("Datafile Basic Validity" and "Test in New Recruit") will do that on the PR.

## Heavy chainaxe

The first conversion copied the 3rd edition profile too literally (AP4, and Unwieldy for the Initiative penalty). It now follows the existing 2nd edition chain weapons, where Strength carries over and AP and the Initiative penalty do not:

| Weapon | Range | S | AP | Type |
|---|---|---|---|---|
| Chainaxe | - | +1 | - | Melee, Shred |
| Heavy chainsword | - | +2 | - | Melee, Shred, Two-handed |
| Heavy chainaxe | - | +3 | - | Melee, Shred, Two-handed |

It costs +5pts everywhere and every link is hidden unless 3rd Edition Units is on.

* **Characters and sergeants:** wherever they can already take a chainaxe or heavy chainsword. Terminators are left out.
* **Assault and Despoiler squads:** in the existing one-in-five group, shared with the power weapons. Every model can take it in a World Eaters army.
* **Veteran Assault and Veteran Despoiler squads:** every model.
* **Legion melee squads, one in five:** Reaver Attack and Aggressor squads, Grey Slayers, Grey Stalkers, Sanctifiers, Raptors, Red-Marked, Terata.

Veteran Assault and Veteran Despoiler squads are also now 0-1 per detachment, the same as Veteran Breachers.
