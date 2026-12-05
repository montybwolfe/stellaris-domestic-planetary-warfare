# How it works

## Who can use it

Player-controlled empires with Fanatic or Absolute Authoritarian ethics. AI empires never see the policy, the stance, or the decisions, and their behaviour is unchanged. Nothing changes in wars against other empires.

## The Domestic Warfare policy

| Option | Allows |
|---|---|
| Outlawed (default) | Nothing. |
| Limited | Authorize Domestic Strikes and the Bombing Run. |
| Unrestricted | Everything Limited allows, plus the Nuclear and Antimatter Bombing Runs, and Colossus and Stellar Cannon strikes on authorised colonies. |

- Lowering the policy to Outlawed, or losing the ethics, ends every bombing run and clears every authorisation.
- Lowering it to Limited ends Nuclear and Antimatter Bombing Runs. Authorisations stay.
- Limited and Unrestricted are in breach of the Galactic Community's Rules of War resolutions (Independent Tribunals, Last Resort Doctrine, and Demobilization Initiative).

## Authorisation

**Authorize Domestic Strikes** is a free planet decision on any of your colonies except the capital, with the policy at Limited or Unrestricted. One authorisation covers bombing runs and superweapons. It never passes to a new owner and is lost if the colony is occupied. **Revoke Strike Authorization** withdraws it and ends any bombing run. A superweapon strike uses it up; bombing runs don't.

## Bombing runs

A bombing run needs an authorised colony and one of your military fleets in its orbit using the **Domestic** bombardment stance. The stance itself has no effect anywhere: a fleet using it never bombards any planet, including enemy planets in a war.

| Decision | Policy | Needs | Ends |
|---|---|---|---|
| Bombing Run | Limited | Any authorised colony | Never by itself. Pops never fall below 1,100. |
| Nuclear Bombing Run | Unrestricted | A habitable planet | Tomb World at 50 Pops or fewer |
| Antimatter Bombing Run | Unrestricted | A habitable planet that isn't a habitat or ring world | Molten World at 50 Pops or fewer |

Each day of a bombing run:

- **Devastation** rises by vanilla's formula: the size of the fleets in orbit with the stance (with vanilla's reduction above 100 command points), times the stance's planet damage, the ships' bombardment bonuses and the planet's bombardment resistance (never below 10%), divided by 1 + 0.08 × planet size.
- **Repair** is held off during the bombing run and for 60 days after it, as vanilla holds it after a bombardment.
- **Armies** on the planet take vanilla's bombardment damage: half above 75% health, double below 25%.
- **Pops** die once Devastation passes 25%: a daily chance of Devastation × 0.2 × the matching vanilla stance's kill chance, with a 10-day cooldown and up to 200 Pops a time, never below that stance's floor.
- **Commander traits** that change bombardment Pop or army damage (such as Surgical Bombardment, Abduction Protocol, and Careful) scale the kill chance and army damage, averaged over the fleets taking part.
- **Districts** may be wrecked into Ruined Districts: 0.2% a day per built district for the Bombing Run (vanilla's rate), 0.3% for Nuclear and 0.4% for Antimatter. A planet always keeps two built districts.
- **Buildings** may be ruined at the same rates, as vanilla's collateral damage does. Ruined buildings can be repaired; the capital building is never hit.
- **Nuclear Bombing Runs** add a Radioactive Wasteland, City Ruins or Bomb Crater at every 20% Devastation (five at most per planet, so restarting a bombing run doesn't add them again). **Antimatter Bombing Runs** add a Volcanic Crater or City Ruins at every 12.5% (eight at most per planet). They wait while fewer than two districts are free.

While a bombing run lasts, the planet counts as bombarded where vanilla checks for it: Pops can't be resettled off it and refugees aren't sent to it.

A bombing run stops when you **End** it from the colony's decisions, when no fleet with the stance is left in orbit (with a **Bombing Run Halted** message), or when the policy or ethics no longer allow it. Devastation and blockers stay when a bombing run stops.

## Colossus and Stellar Cannon

With the policy at Unrestricted:

- A **Colossus** can target an authorised colony with World Cracker, Global Pacifier, Neutron Sweep, Toxifier, or Devolution Beam. Divine Enforcer, Deluge, and the other weapons vanilla already allows on your own worlds are unchanged.
- The **Stellar Cannon** can fire on a system where every colony is yours, under your control and authorised, none is the capital, and no other empire's fleet is present.
- Empires with a crisis ascension perk can't use superweapons on their own colonies.

## Opinion, Trust, and Threat

Vanilla gives no diplomatic reaction when an empire attacks its own colony, so these are the only costs.

**Who reacts:** every regular empire in contact with you (and a xenophile Awakened Empire), except Fanatic Xenophobes and empires that allow purging. **Allies** are federation members, defensive pact partners, and your subjects. They take a heavier Opinion penalty instead and also lose Trust.

| | Other empires, a month (cap) | Allies, a month (cap) | Allies' Trust, a month |
|---|---|---|---|
| Bombed its own People (Bombing Run) | -5 (-50) | -14 (-150) | -5 |
| Nuked its own People (Nuclear) | -10 (-120) | -35 (-400) | -10 |
| Slagged its own World (Antimatter) | -16 (-200) | -85 (-1,000) | -15 |

| Strike | Other empires (cap) | Allies (cap) | Allies' Trust | Threat |
|---|---|---|---|---|
| Cracked its own World (World Cracker) | -200 (-1,000) | -1,000 (-1,500) | -100 | +3 |
| Incinerated its own World (Stellar Cannon) | -200 (-1,000) | -1,000 (-1,500) | -100 | none |
| Sterilized its own World (Neutron Sweep) | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Global Pacifier, Toxifier, Devolution Beam | none | none | none | +3 |

- Values scale with the reacting empire's ethics, as vanilla's genocide penalty does. Egalitarian empires take ×2, Fanatic Egalitarian ×3 and Absolute Egalitarian ×4. Xenophile empires, and the others vanilla counts as valuing other species (such as Rogue Servitors and Empath hives), take ×2, Fanatic Xenophile ×4 and Absolute Xenophile ×5. The increases add up for an empire that is both.
- Opinion penalties decay at the usual rate. Trust can't fall below zero.

## Where it differs from a vanilla bombardment

- **Revolts:** vanilla keeps a bombarded planet out of unrest events and revolts. Here a colony under a bombing run can still revolt, because people bombed by their own government grow desperate.
- **Bombardment events**, such as surrender, don't fire on your own colonies.
- **Visuals:** planets under a bombing run don't show the usual bombardment explosions. Instead, the planet gets a modifier named after the bombing run, with the same icon as that bombing run's decision.

## For modders: replaced vanilla files

To let superweapons target your own colonies and make a bombing run count as a bombardment, the mod replaces these vanilla pieces:

- the five Colossus targeting triggers (`can_destroy_planet_with_PLANET_KILLER_*`),
- the Stellar Cannon's `dyson_shoot` action (`common/scripted_actions/04_dyson_gun.txt`),
- the Colossus result popups (`planet_destruction` events 101, 102, 210, 301, 801, and 901) and their texts,
- the Fanatic and Absolute Authoritarian ethics (`common/ethics/zz_domwar_ethics.txt`), with one added tag so the policy shows in their list of unlocks,
- the `can_resettle_colony` game rule, the refugee triggers and `refugee_pop_effect`, and two small triggers that check for bombardment (`is_planet_eligible_for_treasure_planet`, `has_90_happiness_golden_leader`),
- the `can_orbital_bombard` game rule (one added line), so a fleet on the Domestic stance never bombards anything itself.

Each is a copy of vanilla 4.6.1 with one marked branch added. A mod that changes the same pieces can win or lose them depending on load order. The bombing runs keep working either way, and only superweapon strikes on your own colonies and those bombardment checks are affected.
