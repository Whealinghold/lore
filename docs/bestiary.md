# Bestiary

## Beasts

Wildlife and pastoral livestock. Most beasts drop into *livestock_loot*, *forage_loot*, or *beast_loot* tables and several carry a `resource_profile` tying their slaughter to site-level resource depletion (wildlife, livestock, or bee populations running short at nearby hunting camps, farms, or logging camps).

| Name | Tier range | Level | Elite | HP | AC | Attack | Primary damage | AI archetype |
|----|----|----|----|----|----|----|----|----|
| Sheep | 1 | 1 | No | 10 | 11 | +2 | 1d3 bludgeoning | Passive |
| Waterfowl | 1–2 | 1 | No | 8 | 12 | +2 | 1d3 piercing | Skittish |
| Goat | 1–2 | 2 | No | 14 | 13 | +3 | 1d4+1 bludgeoning | Passive |
| Cattle | 1–2 | 2 | No | 18 | 12 | +3 | 1d4+1 bludgeoning | Passive |
| Wild Bee Swarm | 1–3 | 2 | No | 12 | 14 | +3 | 1d4 piercing | Swarm |
| Deer | 1–3 | 3 | No | 18 | 14 | +4 | 1d4+1 bludgeoning | Skittish |
| Lesser Highland Wolf | 1–3 | 2 | No | 21 | 19 | +10 | 1d6+2 piercing | Skirmisher |
| Moorland Boar | 2–5 | 4 | No | 32 | 21 | +14 | 1d10+4 piercing | Aggressive |
| Boar | 2–4 | 5 | No | 28 | 15 | +6 | 1d6+2 slashing | Aggressive |
| Mountain Goat | 2–4 | 5 | No | 22 | 15 | +5 | 1d6+2 bludgeoning | Skittish |
| Highland Wolf | 2–5 | 8 | No | 40 | 23 | +14 | 1d8+4 piercing | Skirmisher |
| Fen Crawler | 3–6 | 6 | No | 35 | 21 | +12 | 1d10+5 piercing | Skirmisher |
| Highland Wolf Pack Leader | 4–7 | 11 | No | 58 | 29 | +20 | 1d12+5 piercing | Aggressive |
| Solitary Longfang (moor alpha) | 5–8 | 10 | **Yes** | 105 | 25 | +16 | 1d10+5 piercing | Aggressive |

**Sheep** — *"A woolly sheep, browsing short grass at the field's edge."* Common pastoral livestock; its slaughter applies a small `livestock_depleted` halt to pastoral sites.

**Waterfowl** — *"A flock of ducks or geese bursting from reeds at the water's edge."* River and fen game, high flee threshold (0.7); depletion halts hunting and farming sites.

**Goat** — *"A nimble goat with curved horns and a wary stare."* Hardy livestock on marginal ground.

**Cattle** — *"A heavy domesticated cow, grazing placidly in pasture."* Docile pastoral livestock; a `kick` is its only attack.

**Wild Bee Swarm** — *"A humming swarm of wild bees clinging to a hollow trunk or rocky crevice."* Immune to bludgeoning, piercing, and slashing damage as a swarm; its swarm sting inflicts *poisoned*. Destroying hives depletes pollination and forage yields at farms and logging camps.

**Deer** — *"A slender deer poised at the forest edge, ears twitching."* Common forest and edge game with a high flee threshold (0.6).

**Lesser Highland Wolf** — *"A lean, hungry wolf prowling the moors in search of prey."* The entry-level wolf threat for adventurers leaving Stánford; carries the `wolf_pack` friends tag so groups auto-party in a room.

**Moorland Boar** — *"A thick-set boar with bristling fur and formidable tusks."* Gores with `rushing gore` and can trample foes prone; a stubbornly low flee threshold (0.1) means it rarely retreats.

**Boar** — *"A lean wild boar rooting through leaf litter."* A charge attack can knock targets prone; contributes to `wildlife_depleted` pressure at hunting and logging sites.

**Mountain Goat** — *"A shaggy goat clinging to a crag, horns hooked against the sky."* Highland game with cold resistance 3; its slaughter slows highland hunting and mining production.

**Highland Wolf** — *"A mature wolf with thick grey fur and wary golden eyes."* Mid-tier moorland threat; its `pack tactics` buff grants a flanking bonus when packmates are present.

**Fen Crawler** — *"A hunched, amphibious predator with mottled skin and lidless eyes."* A marsh ambush predator; toxic bite inflicts *sickened* and its mud grab can pin a target (*grabbed*).

**Highland Wolf Pack Leader** — *"A massive alpha wolf with battle-scarred muzzle and commanding presence."* Its bone-crushing bite is backed by an `alpha howl` that frightens enemies; low flee threshold (0.2) reflects alpha dominance.

**Solitary Longfang** (archetype id `moor_alpha`) — *"A solitary wolf grown far larger than any pack leader, fangs cracked and yellowed from a hunting life spent mostly alone. It ranges the high moor where the barrows' old quiet has begun to bleed outward, driving the deer it once shared ground with toward the lowland farms."* An elite lone predator above the pack leader tier, native to the *far_highland* region where barrow dread bleeds into open moorland. Rending bite, a fear-inflicting remnant howl, and a unique `moor ambush` pounce (2d6+5 slashing, inflicts prone) round out its kit. Carries the `wolf_pack` friends tag so it can still appear trailed by ordinary highland wolves — its remnant followers.

------------------------------------------------------------------------

## Humanoids

Human outlaws of the March — deserters and bandits displaced by the same frontier garrison cuts and land requisitions that drive much of the region's low-grade conflict.

| Name | Tier range | Level | Elite | HP | AC | Attack | Primary damage | AI archetype |
|----|----|----|----|----|----|----|----|----|
| Outlaw Captain | 1–2 | 4 | **Yes** | 43 | 19 | +10 | 1d8+2 slashing | Skirmisher |
| Bandit | 2–5 | 4 | No | 40 | 23 | +14 | 1d8+4 slashing | Skirmisher |
| Deserter | 2–6 | 6 | No | 58 | 27 | +18 | 1d8+4 piercing | Defensive |

**Bandit** — *"A weathered outlaw in worn leather armor, looking for easy prey."* Hit-and-run fighter; its `dirty trick` debuff leaves foes flat-footed.

**Deserter** — *"A ragged soldier in rusted legionary gear, looking to survive."* Legionary-trained and defensively minded, with a shield bash that also inflicts flat-footed; higher flee threshold (0.5) than the bandit reflects a soldier's caution.

**Outlaw Captain** — *"A weathered leader in mismatched gear, legionary buckles over native wool, watching the ford road with a blade already drawn."* An elite tier-2 escalation of the bandit archetype rather than a distinct creature: a cashiered Tyrian auxiliary and displaced Aldamarian tenants working the same band, taking a toll from travelers in place of the pay and land the Empire no longer gives them. Below 30% health her `last stand` grants concealment, letting her use the scrum of her own retreating band to survive one more exchange.

------------------------------------------------------------------------

## Undead

The restless dead of the Northern Barrows — Aldamarian clan warriors bound to their burial mounds by unresolved oaths or druidic sealing gone wrong. All barrow undead share cold immunity, elevated fire and sacred weaknesses (the traditional counters to barrow dead), and resistance to non-magical blunt or edged weapons from their wrappings or armour. None flee (`flee_threshold: 0.0`) — they are bound to their location, not self-preserving.

| Name | Tier range | Level | Elite | HP | AC | Attack | Primary damage | AI archetype |
|----|----|----|----|----|----|----|----|----|
| Lesser Barrow Wight | 1–3 | 2 | No | 15 | 19 | +10 | 1d8+2 slashing | Aggressive |
| Barrow Wight | 4–6 | 10 | No | 48 | 27 | +18 | 1d10+6 slashing | Aggressive |
| Barrow Shade | 5–10 | 15 | No | 54 | 33 | +24 | 1d12+8 cold | Skirmisher |
| Barrow Wight Elder | 7–10 | 17 | No | 54 | 33 | +24 | 2d8+8 slashing | Aggressive |
| Barrow-Wight Lord | 8–10 | 18 | **Yes** | 217 | 33 | +24 | 2d8+6 slashing | Tank |
| Ancient Barrow Shade | 10 | 20 | No | 64 | 35 | +26 | 2d6+8 draining | Ranged |

**Lesser Barrow Wight** — *"A desiccated corpse clad in tattered wrappings, eyes burning with cold fire."* The lowest-tier undead threat in barrow complexes; draining touch applies the *drained* condition.

**Barrow Wight** — *"A bound corpse in ancient wrappings, hollow eyes burning with cold fire."* Mid-tier barrow guardian; raking claws and draining touch as its core kit.

**Barrow Shade** — *"A translucent humanoid form with glowing eyes, drifting without footsteps."* Fully incorporeal — immune to bludgeoning, piercing, slashing, and cold. Chilling touch slows targets; `phase through` grants concealment for hit-and-run tactics.

**Barrow Wight Elder** — *"A towering corpse in gold-threaded wrappings, burning eyes radiating ancient hate."* A high-tier zone guardian; adds a `dread aura` that frightens nearby foes on top of the standard wight kit.

**Barrow-Wight Lord** — *"A chieftain's corpse holds the high seat of the barrow, a ring-sword drawn across its knees and a torc of blackened gold fused to its throat."* The ranking guardian of the deep barrows — an elite, tank-archetype boss that holds ground rather than chasing. Still wields a weapon (`oath-sworn blade`) rather than bare claws, marking it as a chieftain buried in office rather than an ordinary corpse-guardian. Below half health, `unspent vow` grapples and drains in the same strike. In life, this was a highland chieftain who swore to guard the barrow against grave-robbers and the restless dead — a sound oath that was simply never given an end clause, and has now outlasted every purpose it once served.

**Ancient Barrow Shade** — *"A towering shadow form with blazing eyes, radiating ancient malice."* The apex incorporeal undead, tier 10 only. Life drain and a ranged freezing ray are backed by `shadow teleport` for repositioning; the highest sacred weakness (12) and aetheric weakness (8) of any catalogued undead.

------------------------------------------------------------------------
