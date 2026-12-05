<p align="center"><img src="docs/images/banner.png" width="100%" alt="Domestic Planetary Warfare"></p>

In vanilla Stellaris, your fleets can bombard any world except your own. This mod lets a Fanatic or Absolute Authoritarian empire turn its fleets and superweapons on its own colonies when they rebel, shelter the wrong faction, or simply defy it.

Only player-controlled empires can use it, and the AI never does. Wars against other empires work exactly as before.

<p align="center"><img src="docs/images/policy.jpg" width="680" alt="The Domestic Warfare policy under Military, with its Outlawed, Limited, and Unrestricted options"></p>

<p align="center"><img src="docs/images/authorise.jpg" width="680" alt="The Authorize Domestic Strikes decision on a colony"></p>

The Domestic Warfare policy, and the decision that authorises strikes on one colony.

Built for Stellaris 4.6.

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851078983), then turn the mod on in your playset in the Paradox Launcher. Its place in the load order only matters next to mods that change the same rules (see [Compatibility](#compatibility)).

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\domestic-planetary-warfare`. Copy its `descriptor.mod` up one level as `domestic-planetary-warfare.mod` and add the line `path="mod/domestic-planetary-warfare"` to that copy. The launcher then lists it.

## Using it

1. Your empire must be Fanatic or Absolute Authoritarian.
2. Change the new **Domestic Warfare** policy, under Military, from Outlawed to Limited or Unrestricted. Limited allows the Bombing Run. Unrestricted adds the Nuclear and Antimatter Bombing Runs and superweapon strikes.
3. Enact the **Authorize Domestic Strikes** decision on the colony you want to strike. It costs nothing and only marks the colony as a target. **Revoke Strike Authorization** cancels it. Your capital can never be authorised.
4. Move a military fleet into orbit of the colony and set its bombardment stance to **Domestic**. The stance does nothing on its own, and a fleet using it never bombards any other planet, even in a war.
5. Enact one of the bombing run decisions on the colony.

A bombing run continues until you end it from the colony's decisions, no fleet on the Domestic stance remains in orbit, or your policy or ethics stop allowing it. Devastation, ruined districts, and blockers remain afterwards.

<p align="center"><img src="docs/images/stance.jpg" alt="A fleet set to the Domestic bombardment stance, with its tooltip"></p>

A fleet on the Domestic bombardment stance. It never bombards any other planet.

<p align="center"><img src="docs/images/decision.jpg" width="310" alt="The Antimatter Bombing Run and Bombing Run decisions"></p>

The bombing run decisions on an authorised colony.

## Bombing runs

Bombing runs follow the normal bombardment rules. Bigger fleets work faster, planetary shields slow them down, and commander traits such as Surgical Bombardment change how many Pops die. Pops start dying once Devastation passes 25%.

- **Bombing Run** (Limited) matches the Indiscriminate stance. It can ruin districts and buildings but never kills the last 1,100 Pops, and it continues until you end it.
- **Nuclear Bombing Run** (Unrestricted) matches the Armageddon stance, but ruins districts faster and leaves Radioactive Wasteland, City Ruins, and Bomb Crater blockers. When 50 Pops or fewer remain, the planet becomes a Tomb World.
- **Antimatter Bombing Run** (Unrestricted) ruins districts fastest and leaves Volcanic Crater and City Ruins blockers. When 50 Pops or fewer remain, the planet melts into a Molten World and the colony is lost.

No bombing run ruins the last two districts or the capital building. Bombing runs don't show bombardment explosions. Instead, the planet gets a modifier with the bombing run's name and icon.

<p align="center"><img src="docs/images/run.jpg" alt="A colony under a Bombing Run, with Devastation rising and the End Bombing Run decision"></p>

A colony under a Bombing Run, with Devastation rising and the decision to end it.

<p align="center">
<img src="docs/images/nuclear_ending.jpg" width="49%" alt="The message when a Nuclear Bombing Run leaves a Tomb World">
<img src="docs/images/antimatter_ending.jpg" width="49%" alt="The message when an Antimatter Bombing Run leaves a Molten World">
</p>

The end of a Nuclear Bombing Run and of an Antimatter Bombing Run.

## Superweapons

With the policy at Unrestricted, your Colossus can use the World Cracker, Global Pacifier, Neutron Sweep, Toxifier, or Devolution Beam on an authorised colony. The other Colossus weapons, such as the Divine Enforcer and Deluge Machine, work as they do in vanilla. Your Stellar Cannon can fire on a system if every colony in it is yours and authorised, none of them is your capital, and no other empire has a fleet there. Each strike removes the authorisation from every colony it hits. Authorise them again before the next one.

<p align="center"><img src="docs/images/stellar_cannon.jpg" width="527" alt="The message after the Stellar Cannon fires on your own system"></p>

A Stellar Cannon strike on your own system.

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

Opinion penalties fade at the usual rate. Setting Domestic Warfare to Limited or Unrestricted also breaks the Galactic Community's Rules of War resolutions: Independent Tribunals, Last Resort Doctrine, and Demobilization Initiative.

Unlike a normal bombardment, a bombing run doesn't stop the colony from revolting. People bombed by their own government grow desperate.

## Compatibility

The bombing runs need no DLC, and the superweapons need their usual DLC. Like any mod that changes game files, it changes the game's checksum, so Ironman games won't earn achievements while it's on.

The mod overrides the Colossus and Stellar Cannon targeting rules, a few bombardment checks, and the Fanatic and Absolute Authoritarian ethics. If another mod changes the same rules or ethics, load order decides which version the game uses. A clash can only affect superweapon strikes on your own colonies, those bombardment checks, and those two ethics: you lose either the other mod's changes to them or the policy line in their list of unlocks. Otherwise, load order doesn't matter. Modders can find the full list of replaced files in [how it works](docs/BEHAVIOR.md#for-modders-replaced-vanilla-files).

Removing the mod from a save in progress hasn't been tested.

### Proper 4K UI

[Proper 4K UI (x1.8) for UIOD](https://steamcommunity.com/sharedfiles/filedetails/?id=3846408463) enlarges vanilla's bombardment stance buttons, but it can't know about this mod's Domestic button, which stays at vanilla size. If you use it, also subscribe to the [Proper 4K UI patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3851174434) and load it after both mods. It only swaps in an enlarged Domestic button. Its files are in [patches/proper-4k-ui](patches/proper-4k-ui).

## Help and development

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/issues). Common questions are in [Help](SUPPORT.md), and the exact rules are in [how it works](docs/BEHAVIOR.md). See the [changelog](CHANGELOG.md) for what's new.

Domestic Planetary Warfare is free and open source ([MIT](LICENSE)).
