# How it works

## Who can use it

Regular empires played by a person, with Fanatic or Absolute Authoritarian ethics. The AI never sees the policy, the stance or the decisions, and its behaviour is unchanged. Nothing changes against other empires.

## The Domestic Warfare policy

| Option | Allows |
|---|---|
| Outlawed (default) | Nothing. |
| Limited | Authorising domestic strikes, and the Bombing Run. |
| Unrestricted | Everything Limited allows, plus the Nuclear and Antimatter Bombing Runs, and Colossus and Stellar Cannon strikes on authorised colonies. |

- Lowering the policy to Outlawed, or losing the ethics, ends every run and clears every authorisation.
- Lowering it to Limited ends Nuclear and Antimatter runs. Authorisations stay.
- Everything is checked again when it's used, so the policy alone grants nothing.
- Limited and Unrestricted are in breach of the Galactic Community's Rules of War resolutions (Independent Tribunals, Last Resort Doctrine, Demobilization Initiative).

## Authorisation

**Authorize Domestic Strikes** is a free planet decision on any of your colonies except the capital, with the policy at Limited or Unrestricted. One authorisation covers every domestic weapon. It never passes to a new owner and is lost if the colony is occupied. **Revoke Strike Authorization** withdraws it and ends any run. A superweapon strike uses it up; bombing runs don't.

## Bombing runs

A run needs an authorised colony and one of your military fleets in its orbit using the **Domestic** bombardment stance. The stance itself has no effect anywhere: a fleet using it never bombards any planet, including enemy planets in a war.

| Decision | Policy | Needs | Ends |
|---|---|---|---|
| Bombing Run | Limited | | Never by itself. Pops die down to 1,100. |
| Nuclear Bombing Run | Unrestricted | a habitable world | Tomb World at 50 pops or fewer |
| Antimatter Bombing Run | Unrestricted | a habitable natural world | Molten World; the colony and its pops are gone |

Each day of a run:

- **Devastation** rises by vanilla's formula: the size of the fleets in orbit with the stance (with vanilla's reduction above 100 command points), times the stance's planet damage, the ships' bombardment bonuses (read in steps of 25%) and the planet's bombardment resistance (in steps of 10%, never below 10%), divided by 1 + 0.08 × planet size.
- **Repair** is held off during the run and for 60 days after it, as vanilla holds it after a bombardment.
- **Armies** on the planet take vanilla's bombardment damage: half above 75% health, double below 25%.
- **Pops** die once devastation passes 25%: a daily chance of devastation × 0.2 × the stance's kill chance, with a 10-day cooldown and up to 200 pops a time, never below the stance's floor.
- **Leader traits** that change bombardment pop or army damage (Surgical Bombardment, Abduction Protocol, Careful and others) scale the kill chance and army damage, read per ship in steps of 10% and averaged over the fleets on the run.
- **Districts** may be wrecked into Ruined Districts: 0.2% a day per built district for the Bombing Run (vanilla's rate), 0.3% for Nuclear and 0.4% for Antimatter. A planet always keeps two built districts.
- **Buildings** may be ruined at the same rates, as vanilla's collateral damage does. Ruined buildings can be repaired; the capital building is never hit.
- **Nuclear** runs add a Radioactive Wasteland, City Ruins or Bomb Crater at every 20% devastation (five in all over the planet's life, so calling a run off and ordering it again adds none twice). **Antimatter** runs add a Volcanic Crater or City Ruins at every 12.5% (eight in all over the planet's life). They wait while fewer than two districts are free.

The vanilla devastation penalties (housing, amenities, jobs, growth) apply as usual because the devastation is real. While a run lasts the planet also counts as bombarded where vanilla checks for it: pops can't be resettled off it and refugees aren't sent to it.

A run stops when you **End** it from the colony's decisions, when no fleet with the stance is left in orbit (with a **Bombing Run Halted** message), or when the policy or ethics no longer allow it. Devastation and blockers stay when a run stops.

## Colossus and Stellar Cannon

With the policy at Unrestricted:

- A **Colossus** can target an authorised colony with World Cracker, Global Pacifier, Neutron Sweep, Toxifier or Devolution Beam. Divine Enforcer, Deluge, Nanobots and the other weapons vanilla already lets you use on your own worlds are unchanged.
- The **Stellar Cannon** can fire on a system where every colony is yours, under your control and authorised, none is the capital, and no other empire's fleet is present.
- Empires with a crisis ascension perk can't use superweapons on their own colonies.

## Opinion, trust and threat

Vanilla gives no diplomatic reaction when an empire attacks its own colony, so these are the only costs.

**Who reacts:** every regular empire in contact with you (and the xenophile Awakened Empire), except purger AIs and Fanatic Xenophobes. **Allies** are federation members, defensive pact partners and your subjects; they get a heavier penalty instead and also lose trust.

| | Others, per month (cap) | Allies, per month (cap) | Ally trust |
|---|---|---|---|
| Bombed its own People (Bombing Run) | -5 (-50) | -14 (-150) | -5 a month |
| Nuked its own People (Nuclear) | -10 (-120) | -35 (-400) | -10 a month |
| Slagged its own World (Antimatter) | -16 (-200) | -85 (-1000) | -15 a month |

| Strike | Others, per strike (cap) | Allies, per strike (cap) | Ally trust | Threat |
|---|---|---|---|---|
| Cracked its own World (World Cracker) | -200 (-1000) | -1000 (-1500) | -100 | +3 |
| Incinerated its own World (Stellar Cannon) | -200 (-1000) | -1000 (-1500) | -100 | none |
| Sterilized its own World (Neutron Sweep) | -120 (-600) | -400 (-1500) | -100 | +3 |
| Global Pacifier, Toxifier, Devolution Beam | none | none | none | +3 |

- Values scale with the reacting empire's ethics, as vanilla's genocide penalty does: ×2 for egalitarian or xenophile, ×3 for fanatic, ×4 for absolute.
- They decay at vanilla's usual rate. Trust can't fall below zero.

## Where it differs from a vanilla bombardment

- **Revolts:** vanilla keeps a bombarded planet out of unrest events and revolts. A bombed colony here can still revolt; that's intended.
- **Bombardment events** (surrender and the like) don't fire; none of them applies to your own colony.
- **Visuals:** the game's bombardment flashes aren't drawn. The planet shows a run marker instead.
