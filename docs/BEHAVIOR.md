# How it works

## Who can use it

Player-controlled empires with Fanatic or Absolute Authoritarian ethics that aren't Pacifist or Nomadic Empires. Hive minds and machine intelligences have no ethics, so they never qualify. AI empires never see the policy, the stance, or the decisions, and their behaviour is unchanged. Nothing changes in wars against other empires.

## The Domestic Warfare policy

| Option | Allows |
|---|---|
| Outlawed (default) | Nothing. |
| Limited | Authorize Domestic Strikes and Conventional Bombardment. |
| Unrestricted | Everything Limited allows, plus Nuclear and Antimatter Bombardment, and Colossus and Stellar Cannon strikes on authorised colonies. |

- Lowering the policy to Outlawed, or losing the ethics, ends every domestic bombardment and clears every authorisation.
- Lowering it to Limited ends Nuclear and Antimatter Bombardments. Authorisations stay.
- Pacifist empires can't set Limited or Unrestricted. An empire that turns Pacifist is treated like one that loses the ethics.
- Nomadic Empires don't see the policy at all: their Pops live on arkships, not on worlds. It appears once the empire settles. The Authoritarian ethics' line about it doesn't show to them either. This is how vanilla treats the policies nomads can't use (Appropriation, Border Policy).
- Limited and Unrestricted are in breach of the Galactic Community's Rules of War resolutions (Independent Tribunals, Last Resort Doctrine, and Demobilization Initiative), with the usual consequences of a breach. When Independent Tribunals passes, an empire in breach through Domestic Warfare alone gets its own version of the vanilla event. Complying, there or in the Galactic Community's regular letter, sets Domestic Warfare back to Outlawed.
- The Progressive and Prosperity factions list the policy among their demands: "No Domestic Warfare", -10 approval at Limited and -20 at Unrestricted.

## Authorisation

**Authorize Domestic Strikes** is a planet decision costing 50 Influence, on any of your colonies except the capital, with the policy at Limited or Unrestricted. One authorisation covers bombardments and superweapons. It never passes to a new owner and is lost if the colony is occupied. **Revoke Strike Authorization** withdraws it and ends any bombardment. A superweapon strike uses it up; bombardments don't.

## Bombardments

A domestic bombardment needs an authorised colony and one of your military fleets in its orbit using the **Domestic** bombardment stance. The stance itself has no effect anywhere: a fleet using it never bombards any planet, including enemy planets in a war.

| Decision | Policy | Needs | Ends |
|---|---|---|---|
| Conventional Bombardment | Limited | Any authorised colony | Never by itself. It stops killing Pops once 1,100 or fewer remain. |
| Nuclear Bombardment | Unrestricted | The Nuclear Missiles technology, and a planet that vanilla counts as habitable (`habitable_planet`: not a habitat, ring world, hive world, machine world, or Tomb World) | Tomb World at 50 Pops or fewer |
| Antimatter Bombardment | Unrestricted | The Antimatter Missiles technology, and the same kind of planet | Molten World at 50 Pops or fewer |

Empires that grow bio-ships (`country_uses_bio_ships`) can't research missiles, so they can use Conventional Bombardment only: Nuclear and Antimatter show greyed out with the reason. The checks use `has_technology` with vanilla's keys `tech_missiles_1` and `tech_missiles_3`, so a mod that removes or renames those technologies leaves the decisions greyed out.

Each bombardment has its own numbers, used in vanilla's bombardment formulas below:

| | Conventional | Nuclear | Antimatter |
|---|---|---|---|
| Planet damage | 1.0 | 1.5 | 1.25 |
| Army damage | 1.5 | 2.0 | 1.25 |
| Pop kill chance | 0.5 | 1.0 | 1.0 |
| Stops killing Pops at | 1,100 | 50 (then Tomb World) | 50 (then Molten World) |
| Ruin chance a day, per district and per building | 0.2% | 0.3% | 0.4% |

Each day of a bombardment:

- **Devastation** rises by vanilla's formula: the size of the fleets in orbit with the stance (with vanilla's reduction above 100 command points), times the bombardment's planet damage, the ships' bombardment bonuses, and the planet's bombardment resistance (never below 10%), divided by 1 + 0.08 × planet size.
- **Repair** is held off during the bombardment and for 60 days after it, as vanilla holds it after a bombardment.
- **Armies** on the planet take vanilla's bombardment damage: half above 75% health, double below 25%.
- **Pops** die once Devastation passes 25%: a daily chance of Devastation × 0.2 × the bombardment's kill chance, with a 10-day cooldown and up to 200 Pops a time, none once the bombardment's floor is reached.
- **Commander traits** that change bombardment Pop or army damage (such as Surgical Bombardment, Abduction Protocol, and Careful) scale the kill chance and army damage, averaged over the fleets taking part.
- **Districts** may be wrecked into Ruined Districts: at the bombardment's ruin chance for each built district, one roll a day. All three do this, as every vanilla bombardment does. A planet always keeps two built districts.
- **Buildings** may be ruined at the same rates, as vanilla's collateral damage does. Ruined buildings can be repaired; the capital building is never hit.
- **Nuclear Bombardments** add a Radioactive Wasteland, City Ruins, or Bomb Crater at every 20% Devastation (five at most per planet, so restarting one doesn't add them again). A populous world usually reaches its Tomb World, whose features replace them, before 60%. **Antimatter Bombardments** add a Volcanic Crater or City Ruins at every 12.5% (eight at most per planet). Each takes its share of district slots (a Volcanic Crater takes none). It replaces a Ruined District where there is one, otherwise takes a free slot, and otherwise wrecks a built district, but a planet always keeps two built districts; if there's no room to be had, the blocker waits. A planet holds at most five Volcanic Craters, counting any from Seismic Bombing, and an infernal empire gets City Ruins instead. Conventional Bombardments add none, as Indiscriminate adds none.

While a domestic bombardment lasts, the planet counts as bombarded where vanilla checks for it: Pops can't be resettled off it and refugees aren't sent to it.

A bombardment stops when you **End** it from the colony's decisions, when no fleet with the stance is left in orbit, when the policy or ethics no longer allow it, or when the colony becomes your capital. The last three send a **Bombardment Halted** message, and a new capital also loses its authorisation. Devastation, ruins, and blockers stay when it stops. The Tomb World and Molten World endings roll the planet's features afresh for the new planet class (`reroll_deposits`, as vanilla's action.81 does for Armageddon), so the bombardment's blockers are replaced by the new class's own.

## Colossus and Stellar Cannon

With the policy at Unrestricted:

- A **Colossus** can target an authorised colony with World Cracker, Global Pacifier, Neutron Sweep, Toxifier, or Devolution Beam.
- The **Stellar Cannon** can fire on a system where every colony is yours, under your control, and authorised, none is the capital, and no other empire's fleet is present.
- Empires with a crisis ascension perk (Become the Crisis, Galactic Hyperthermia) can't authorise those five Colossus weapons or the Stellar Cannon on their own colonies: vanilla counts every world they destroy towards Menace, with no owner check.

At any policy setting, for an eligible empire: the Divine Enforcer, Deluge Machine, and Planet Smelter, which vanilla already allows on your own colonies, and a Behemoth's Maw (which vanilla allows on any colony but the capital) target as in vanilla, but cost Opinion, Trust, and Threat like the others, and the Deluge's, Smelter's, and Maw's dead count towards State of Fear.

## Opinion, Trust, and Threat

Vanilla gives no diplomatic reaction when an empire attacks its own colony, so these are the only costs.

**Who reacts:** every regular empire in contact with you (and a xenophile Awakened Empire), except Fanatic Xenophobes and genocidal empires such as Fanatic Purifiers. **Allies** are federation members, defensive pact partners, your subjects, and your overlord. They take a heavier Opinion penalty instead and also lose Trust. An empire keeps adding to the Opinion line it already has for an act, so one whose alliance began or ended since keeps its old line until that fades.

| | Other empires, a month (cap) | Allies, a month (cap) | Allies' Trust, a month |
|---|---|---|---|
| Bombed Its Own People (Conventional) | -5 (-50) | -14 (-150) | -5 |
| Nuked Its Own People (Nuclear) | -10 (-120) | -35 (-400) | -10 |
| Slagged Its Own World (Antimatter) | -16 (-200) | -85 (-1,000) | -15 |

| Strike | Other empires (cap) | Allies (cap) | Allies' Trust | Threat |
|---|---|---|---|---|
| Cracked Its Own World (World Cracker) | -200 (-1,000) | -1,000 (-1,500) | -100 | +3 |
| Incinerated Its Own World (Stellar Cannon) | -200 (-1,000) | -1,000 (-1,500) | -100 | none |
| Fed Its Own World to a Behemoth (Maw) | -200 (-1,000) | -1,000 (-1,500) | -100 | +3 |
| Sterilized Its Own World (Neutron Sweep) | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Poisoned Its Own World (Toxifier) | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Devolved Its Own People (Devolution Beam) | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Drowned Its Own People (Deluge Machine) | -90 (-450) | -300 (-1,500) | -100 | +3 |
| Smelted Its Own World (Planet Smelter) | -90 (-450) | -300 (-1,500) | -100 | +3 |
| Converted Its Own World (Divine Enforcer) | -60 (-300) | -200 (-1,500) | -100 | +3 |
| Global Pacifier | none | none | none | +3 |

- Values scale with the reacting empire's ethics, as vanilla's genocide penalty does. Egalitarian empires take ×2, Fanatic Egalitarian ×3 and Absolute Egalitarian ×4. Xenophile empires, and the others vanilla counts as valuing other species (such as Rogue Servitors and Empath hives), take ×2, Fanatic Xenophile ×4 and Absolute Xenophile ×5. The increases add up for an empire that is both.
- Opinion penalties decay at the usual rate. Trust can't fall below zero.

## State of Fear and dissent

Only empires that can use the policy count, and only Pops that were theirs.

**The toll** of one atrocity:

| Atrocity | Toll |
|---|---|
| Bombardment, however it ends | the Pops its strikes killed. Nothing if the colony changed hands or was occupied. An Antimatter Bombardment that ends in a Molten World counts every Pop. |
| World Cracker, Neutron Sweep, Toxifier, Maw | every Pop |
| Devolution Beam | every organic, sapient Pop |
| Global Pacifier | half the Pops: nobody dies, but they are sealed away |
| Deluge Machine (on your own colony) | every Pop without an aquatic trait |
| Planet Smelter (on your own colony) | every Pop that isn't infernal, lithoid, or mechanical |
| Divine Enforcer | nothing: the people are converted, not killed |
| Stellar Cannon | each of your colonies it hit: its Pops × 10%, 25%, or 50% by the Cannon's level, a tenth of that behind a planetary shield. The restored Cannon devastates nothing, so it counts nothing. One shot is one atrocity. |

A strike on a colony under domestic bombardment never counts a Pop the bombardment has already counted. A superweapon counts the Pops when the order is given, less any a bombardment kills (and counts) before it fires. A colony that changes hands before the shot counts nothing.

**Size:** below a toll of 1,000 nothing happens. Otherwise the fear size G = the toll ÷ 400, rounded down, at most 10, and the dissent units U = the toll ÷ 100, rounded down.

**State of Fear:** +G Stability on every world you own, for 720 days. An atrocity with G at least the current one replaces it and restarts the 720 days; a smaller one adds only its dissent. A message says which.

**Dissent:** each atrocity adds U dissent units, 80 at most in all. While the memory lasts, on every world you own:

| Per unit | Value | Limit |
|---|---|---|
| Stability | -0.25 | every unit, 1 to 80 |
| Egalitarian and Pacifist attraction | +2.5% each | units 1 to 40 (+100%) |
| Appalled by Atrocities: Progressive and Prosperity faction approval | -1.25% | units 1 to 40 (-50%) |

Up to 40 units this shows as **Seeds of Dissent**. Past 40, **Open Dissent** replaces it and carries all of it. A Pacifist empire skips the Pacifist attraction and the Prosperity faction's part.

**Local Dissent:** two years after each atrocity, whatever fear holds then, the empire's local dissent grows by 10 points for a major atrocity (remembered for 30 years or more) or 2.5 for a minor one, 40 at most. Until the last of it arrives, the empire shows **Brewing Resentment**, which does nothing of its own. Every world you own has a Stability penalty of the points × its weight × what information control leaves (1 to 0.5), renewed each month:

| Egalitarian and Pacifist Pops on the world | Weight |
|---|---|
| 15% or fewer | 0 |
| 15% to 40% | rising evenly from 0 to 1 |
| 40% | 1 |
| 70% | 1.7 |
| 100% | 2.4 |

A Pacifist empire counts Egalitarian Pops only. Local Dissent fades with the rest of the memory; once the memory runs out, the points start again from 0, and a share still to arrive is dropped.

**Memory:** all units fade together. A new atrocity keeps the later of the current end and today plus its own memory, so a lesser act never shortens a greater one's memory.

| Remembered for | Atrocity |
|---|---|
| 40 years | World Cracker, Toxifier, Maw, Antimatter Bombardment |
| 30 years | Neutron Sweep, Devolution Beam, Deluge Machine, Planet Smelter, Nuclear Bombardment |
| 20 years | Conventional Bombardment, Global Pacifier, Stellar Cannon |

**Information control** is checked each month, so what counts is what you have in force now:

| Source | Dulls the dissent by |
|---|---|
| Information Quarantine edict | 25% |
| Thought Enforcement edict | 25% |
| Enhanced Surveillance edict | 15% |
| Police State civic | 15% |
| Surveillance tenet | 10% |
| State Censorship, or Cyber Censorship | 10% |

They add up to half at most, taken in the order above. Seeds of Dissent, Open Dissent, and Appalled by Atrocities show the dulled amount (faction approval rounded to a whole unit of 1.25%), and the Seeds of Dissent and Open Dissent tooltips say by how much. Each source's own tooltip says its share.

**The guarantee:** counting only Stability, and even at the full halving with the shortest memory, the dissent from any series of atrocities costs more over its life than the fear gives. The game holds a planet's Stability between 0 and 100, so a world at 0 can still gain from fear for two years while every other world pays the dissent.

## Where it differs from a vanilla bombardment

- **Revolts:** vanilla keeps a bombarded planet out of unrest events and revolts. Here a colony under domestic bombardment can still revolt, because people bombed by their own government grow desperate.
- **Bombardment events**, such as surrender, don't fire on your own colonies.
- **No rewards:** bombarding your own colonies earns nothing. A Disciple of the Eater commander gains no Zro from it, a Scorched Earth empire gains no Unity or Hyperthermia progress, and the Eater of Worlds counts no deeds, as they would from a vanilla bombardment. An infernal empire, whose Volcanic Craters would produce Unity, gets City Ruins instead.
- **Visuals:** planets under domestic bombardment don't show the usual bombardment explosions. Instead, the planet gets a modifier named after the bombardment, with the same icon as its decision.

## For modders: replaced vanilla files

To let superweapons target your own colonies and make a domestic bombardment count where vanilla checks for bombardment, the mod replaces these vanilla pieces:

- the five Colossus targeting triggers (`can_destroy_planet_with_PLANET_KILLER_*`),
- the Stellar Cannon's `dyson_shoot` action (`common/scripted_actions/04_dyson_gun.txt`),
- the Colossus result popups (`planet_destruction` events 101, 102, 210, 301, 401, 701, 801, and 901) and their texts,
- the Fanatic and Absolute Authoritarian ethics (`common/ethics/zz_domwar_ethics.txt`), with one added line naming the policy (not shown to Nomadic Empires),
- the `can_resettle_colony` game rule, the refugee triggers and `refugee_pop_effect`, and two small triggers that check for bombardment (`is_planet_eligible_for_treasure_planet`, `has_90_happiness_golden_leader`),
- the `can_orbital_bombard` game rule (one added line), so a fleet on the Domestic stance never bombards anything itself,
- the Progressive and Prosperity demand lists (`common/inline_scripts/pop_faction_types/demands/progressive.txt` and `prosperity.txt`), with two demands added,
- the Rules of War resolutions (`common/resolutions/zz_domwar_resolutions.txt`), with the policy added to their breach checks and a notice for Independent Tribunals,
- the Independent Tribunals breach fix (`common/scripted_effects/zz_domwar_galactic_community_effects.txt`), so complying also outlaws Domestic Warfare,
- the Information Quarantine, Thought Enforcement, and Enhanced Surveillance edicts, the Police State civic, and the Surveillance tenet (`zz_domwar_edicts.txt`, `zz_domwar_civics.txt`, `zz_domwar_tenets.txt`), each with one added tooltip line,
- two texts, restated with one line added (`localisation/english/replace/domwar_vanilla_l_english.yml`): `state_censorship_desc` and `cyber_state_censorship_desc`.

The added tooltip lines show only to empires that use or can use the mod.

Each is a copy of vanilla 4.6.1 with one marked branch added. A mod that changes the same pieces can win or lose them depending on load order. Domestic bombardments, State of Fear, and the dissent keep working either way. Only superweapon strikes on your own colonies, those bombardment checks, the factions' dislike of the policy, the Rules of War breach, and the information-control tooltip lines are affected.

Two kinds of error.log line can name this mod's files without coming from its own logic. `ruin_building effect: failed to find random building` from `domwar_effects.txt` appears when a bombardment's daily roll falls on a planet whose buildings, apart from the capital building, are all already ruined. The game can't count working buildings on their own, and vanilla's own `ruin_building = random_no_capital` calls behave the same way. Lines from `refugee_pop_effect` or `has_any_habitability` that name `zz_domwar_bombardment_state.txt` come from the vanilla script it copies, which is unchanged apart from one marked line.
