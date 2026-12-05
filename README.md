# Domestic Planetary Warfare

In vanilla Stellaris, your fleets can bombard any world except your own. This mod lets a Fanatic Authoritarian empire turn its fleets and superweapons on its own colonies when they rebel, shelter the wrong faction, or simply defy it. Only player-controlled empires can use it. Wars against other empires work exactly as before.

<p><img src="docs/images/policy.jpg" width="791" alt="The Domestic Warfare policy under Military, with its Outlawed, Limited, and Unrestricted options"></p>

<p><img src="docs/images/authorise.jpg" width="680" alt="The Authorize Domestic Strikes decision on a colony"></p>

*The Domestic Warfare policy, and the decision that authorises strikes on one colony.*

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851078983), then turn the mod on in your playset in the Paradox Launcher.

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\domestic-planetary-warfare`. Copy its `descriptor.mod` up one level as `domestic-planetary-warfare.mod` and add the line `path="mod/domestic-planetary-warfare"` to that copy. The launcher then lists it.

## Getting started

1. Your empire must be Fanatic or Absolute Authoritarian.
2. Change the new **Domestic Warfare** policy, under Military, from Outlawed to Limited or Unrestricted. Limited allows the Bombing Run. Unrestricted adds the Nuclear and Antimatter Bombing Runs and superweapon strikes.
3. Enact the **Authorize Domestic Strikes** decision on the colony you want to strike. It costs nothing and only marks the colony as a target. **Revoke Strike Authorization** cancels it. Your capital can never be authorised.
4. Move a military fleet into orbit of the colony and set its bombardment stance to **Domestic**. The stance does nothing on its own, and a fleet using it never bombards any other planet, even in a war.
5. Enact one of the bombing run decisions on the colony.

A bombing run continues until you end it from the colony's decisions, no fleet on the Domestic stance remains in orbit, or your policy or ethics stop allowing it. Devastation, ruined districts, and blockers remain afterwards.

## Bombing runs

Bombing runs follow the normal bombardment rules. Bigger fleets work faster, planetary shields slow them down, and commander traits such as Surgical Bombardment change how many Pops die. Pops start dying once Devastation passes 25%.

- **Bombing Run** (Limited) matches the Indiscriminate stance. It can ruin districts and buildings but never kills the last 1,100 Pops, and it continues until you end it.
- **Nuclear Bombing Run** (Unrestricted) matches the Armageddon stance, but ruins districts faster and leaves Radioactive Wasteland, City Ruins, and Bomb Crater blockers. When 50 Pops or fewer remain, the planet becomes a Tomb World.
- **Antimatter Bombing Run** (Unrestricted) ruins districts fastest and leaves Volcanic Crater and City Ruins blockers. When 50 Pops or fewer remain, the planet melts into a Molten World and the colony is lost.

No bombing run ruins the last two districts or the capital building. Bombing runs don't show bombardment explosions. Instead, the planet gets a modifier with the bombing run's name and icon.

## Superweapons

With the policy at Unrestricted, your Colossus can use the World Cracker, Global Pacifier, Neutron Sweep, Toxifier, or Devolution Beam on an authorised colony. Your Stellar Cannon can fire on a system if every colony in it is yours and authorised, none of them is your capital, and no other empire has a fleet there. Each strike removes the colony's authorisation. Authorise it again before the next one.

## What the galaxy thinks

Every empire you have contact with reacts, except Fanatic Xenophobes and empires that allow purging. Your allies (federation members, defensive pact partners, and subjects) take a heavier Opinion penalty and also lose Trust in you.

Each month of a bombing run costs the Opinion and Trust shown below. Opinion stops falling at the cap in brackets. The figures are for an ordinary empire. Egalitarian and Xenophile empires react two to five times as strongly, depending on how firmly they hold the ethic.

| Bombing run | Other empires | Allies | Allies' Trust |
|---|---|---|---|
| Bombing Run | -5 (-50) | -14 (-150) | -5 |
| Nuclear Bombing Run | -10 (-120) | -35 (-400) | -10 |
| Antimatter Bombing Run | -16 (-200) | -85 (-1,000) | -15 |

A superweapon strike costs the Opinion and Trust shown once. Repeated strikes stack up to the cap in brackets. A Colossus strike also adds the usual Threat for its weapon.

| Strike | Other empires | Allies | Allies' Trust | Threat |
|---|---|---|---|---|
| World Cracker | -200 (-1,000) | -1,000 (-1,500) | -100 | +3 |
| Stellar Cannon | -200 (-1,000) | -1,000 (-1,500) | -100 | none |
| Neutron Sweep | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Global Pacifier, Toxifier, Devolution Beam | none | none | none | +3 |

Opinion penalties fade at the usual rate. Limited and Unrestricted also break the Galactic Community's Rules of War resolutions: Independent Tribunals, Last Resort Doctrine, and Demobilization Initiative.

Unlike a normal bombardment, a bombing run doesn't stop the colony from revolting. People bombed by their own government grow desperate.

## Screenshots

<p><img src="docs/images/stance.jpg" width="100%" alt="A fleet set to the Domestic bombardment stance, with its tooltip"></p>

*A fleet on the Domestic bombardment stance. It never bombards any other planet.*

<p><img src="docs/images/run.jpg" width="100%" alt="A colony under a Bombing Run, with Devastation rising and the End Bombing Run decision"></p>

*A colony under a Bombing Run, with Devastation rising and the decision to end it.*

<p>
<img src="docs/images/decision.jpg" width="38%" alt="The Antimatter Bombing Run and Bombing Run decisions">
<img src="docs/images/nuclear_ending.jpg" width="61%" alt="The message when a Nuclear Bombing Run leaves a Tomb World">
</p>

*The bombing run decisions, and the end of a Nuclear Bombing Run.*

<p>
<img src="docs/images/antimatter_ending.jpg" width="51.6%" alt="The message when an Antimatter Bombing Run leaves a Molten World">
<img src="docs/images/stellar_cannon.jpg" width="47.4%" alt="The message after the Stellar Cannon fires on your own system">
</p>

*The end of an Antimatter Bombing Run, and a Stellar Cannon strike on your own system.*

## Compatibility

Built for Stellaris 4.6. The bombing runs need no DLC, and the superweapons need their usual DLC. The mod changes the game checksum, so Ironman games won't earn achievements.

The mod overrides the Colossus and Stellar Cannon targeting rules and a few bombardment checks. If another mod changes the same rules, load order decides which version the game uses. A clash can only affect superweapon strikes on your own colonies and those bombardment checks. Otherwise, load order doesn't matter. The [full list](docs/BEHAVIOR.md#for-modders-replaced-vanilla-files) is for modders.

Removing the mod from a save in progress hasn't been tested.

## Help and source

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/issues). Common questions are in [Help](SUPPORT.md), and the full rules are in [how it works](docs/BEHAVIOR.md). See the [changelog](CHANGELOG.md) for what's new.

Released under the [MIT licence](LICENSE).
