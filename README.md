# Domestic Planetary Warfare

In vanilla Stellaris your fleets will bombard anyone's world but your own. A colony that riots, harbours the wrong faction or simply forgets its place can only be argued with. This mod gives a Fanatic Authoritarian state the other option.

Adopt the new **Domestic Warfare** policy, authorise strikes on a colony, park a fleet over it with the **Domestic** bombardment stance, and order a bombing run from the colony's decisions. At the top level the same authorisation also lets your Colossus and Stellar Cannon fire on your own worlds. The galaxy notices, and your allies are appalled.

| | |
|---|---|
| ![The Domestic Warfare policy and its three levels](docs/images/policy.jpg) | ![The Bombing Run decision and what it will do](docs/images/decision.jpg) |
| ![A colony under a Bombing Run](docs/images/run.jpg) | ![The end of a Nuclear Bombing Run](docs/images/nuclear_ending.jpg) |

Built for Stellaris 4.6. No DLC is needed for the bombing runs; the superweapons need whatever DLC gives you the weapon.

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851078983), then turn the mod on in your playset in the Paradox Launcher.

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\domestic-planetary-warfare`. Copy its `descriptor.mod` up one level as `domestic-planetary-warfare.mod` and add the line `path="mod/domestic-planetary-warfare"` to that copy. The launcher then lists it.

## Using it

1. **Be Fanatic (or Absolute) Authoritarian**, and play the empire yourself. The AI never sees any of this.
2. **Set the Domestic Warfare policy** (Military) to Limited or Unrestricted.
   - **Outlawed** (default): nothing.
   - **Limited**: authorisations and the Bombing Run.
   - **Unrestricted**: also the Nuclear and Antimatter Bombing Runs, and Colossus and Stellar Cannon strikes on authorised colonies.
3. **Authorize Domestic Strikes** on the colony, from its planet decisions. It's free, does no damage, and can be revoked at any time. Your capital can never be authorised.
4. **Send a military fleet** into orbit and set its bombardment stance to **Domestic**. The stance does nothing by itself.
5. **Order the run** from the colony's decisions:

| Run | Policy | Ends |
|---|---|---|
| Bombing Run | Limited | Never by itself. Devastation reaches 100% and pops die down to 1,100. Districts may be wrecked. |
| Nuclear Bombing Run | Unrestricted | The colony becomes a Tomb World when 50 pops or fewer are left. Leaves radioactive wasteland, city ruins and craters. |
| Antimatter Bombing Run | Unrestricted | The world melts into an uninhabitable Molten World. The colony and everyone on it are gone. |

Damage, pop deaths, army damage, wrecked districts and ruined buildings follow vanilla's own bombardment numbers, so a bigger fleet works faster, a planetary shield slows it down, and a Surgical Bombardment admiral spares more people. As in a real bombardment, nobody can resettle off the planet or flee to it as a refugee while a run lasts. A run stops when you **End** it from the colony's decisions, when no fleet with the stance is left in orbit, or when the policy no longer allows it. The planet shows a marker while a run is under way.

**Colossus and Stellar Cannon.** With the policy at Unrestricted, a Colossus can target an authorised colony with its usual order (World Cracker, Global Pacifier, Neutron Sweep, Toxifier or Devolution Beam). The Stellar Cannon can fire on a system where every colony is yours and authorised, none is the capital, and no other empire's fleet is present. A strike uses up the authorisation.

**What it costs you.** Every empire in contact thinks less of you while a run lasts, and much less after a superweapon strike. Your allies (federation members, defensive pact partners and subjects) take it far harder and lose trust in you every month of a run. Superweapon strikes add the same threat vanilla gives for that weapon. Limited and Unrestricted breach the Galactic Community's Rules of War resolutions. Bombed colonies also get unhappy, and revolts are possible; that's intended.

## Compatibility

Like any mod that changes game files, it changes the checksum, so Ironman games won't earn achievements while it's on.

It adds its own policy, stance, decisions and events, and it replaces a few vanilla pieces so the superweapons accept your own colonies:

- the five Colossus targeting triggers (`can_destroy_planet_with_PLANET_KILLER_*`),
- the Stellar Cannon's `dyson_shoot` action (`common/scripted_actions/04_dyson_gun.txt`),
- the Colossus result popups (`planet_destruction` events 101, 102, 210, 301, 801 and 901) and their texts,
- the Fanatic and Absolute Authoritarian ethic descriptions (one added line),
- the `can_resettle_colony` game rule, the refugee triggers and `refugee_pop_effect`, and two small triggers that check for bombardment (`is_planet_eligible_for_treasure_planet`, `has_90_happiness_golden_leader`), so a run counts as a bombardment there too,
- the `can_orbital_bombard` game rule (one added line), so a fleet on the Domestic stance never bombards anything itself.

Each is a copy of vanilla 4.6.1 with one marked branch added. A mod that changes the same pieces (a big overhaul such as Gigastructural Engineering, for example) can win or lose them depending on load order; the bombing runs keep working either way, and only own-colony superweapon strikes and those bombardment checks are affected. Otherwise load order doesn't matter.

Removing it from a save mid-game hasn't been tested. Runs in progress would stop, and devastation and blockers already caused would stay and repair or be cleared normally.

## Help and development

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/issues). Common questions are in [Help](SUPPORT.md), and the exact rules are in [how it works](docs/BEHAVIOR.md). See the [changelog](CHANGELOG.md) for what's new.

Domestic Planetary Warfare is free and open source ([MIT](LICENSE)).
