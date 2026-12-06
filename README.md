<p align="center"><img src="docs/images/banner.png" width="100%" alt="Domestic Planetary Warfare"></p>

In vanilla Stellaris, your fleets can bombard any world except your own. This mod lets a Fanatic or Absolute Authoritarian empire turn its fleets and superweapons on its own colonies when they rebel, shelter the wrong faction, or simply defy it.

Only player-controlled empires can use it, and the AI never does. I thought about letting the AI use it too, but I couldn't trust it to use the decisions reliably or sensibly. Wars against other empires work exactly as before.

<p align="center"><img src="docs/images/policy.jpg" width="680" alt="The Domestic Warfare policy under Military, with its Outlawed, Limited, and Unrestricted options"></p>

<p align="center"><img src="docs/images/authorise.jpg" width="680" alt="The Authorize Domestic Strikes decision on a colony"></p>

<p align="center"><em>The Domestic Warfare policy, and the decision that authorises strikes on one colony.</em></p>

Built for Stellaris 4.6.

## Install

Subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851078983), then turn the mod on in your playset in the Paradox Launcher. Its place in the load order only matters next to mods that change the same rules (see [Compatibility](#compatibility)).

To install it by hand instead, download a release from [Releases](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/releases) and unzip it to `Documents\Paradox Interactive\Stellaris\mod\domestic-planetary-warfare`. Copy its `descriptor.mod` up one level as `domestic-planetary-warfare.mod` and add the line `path="mod/domestic-planetary-warfare"` to that copy. The launcher then lists it.

## Using it

1. Your empire must be Fanatic or Absolute Authoritarian, and not Pacifist. Hive minds and machine intelligences have no ethics, so they can't use it. Nomadic Empires don't see it at all until they settle.
2. Change the new **Domestic Warfare** policy, under Military, from Outlawed to Limited or Unrestricted. Limited allows Conventional Bombardment. Unrestricted adds Nuclear and Antimatter Bombardment and superweapon strikes.
3. Enact the **Authorize Domestic Strikes** decision on the colony you want to strike. It costs 50 Influence and marks the colony as a target. **Revoke Strike Authorization** cancels it. Your capital can never be authorised.
4. Move a military fleet into orbit of the colony and set its bombardment stance to **Domestic**. The stance does nothing on its own, and a fleet using it never bombards any other planet, even in a war.
5. Enact one of the bombardment decisions on the colony.

A bombardment continues until you end it from the colony's decisions, no fleet on the Domestic stance remains in orbit, your policy or ethics stop allowing it, or the colony becomes your capital. Devastation, ruined districts and buildings, and blockers remain afterwards. A Tomb World or Molten World ending rolls the planet's features afresh.

<p align="center"><img src="docs/images/stance.jpg" alt="A fleet set to the Domestic bombardment stance, with its tooltip"></p>

<p align="center"><em>A fleet on the Domestic bombardment stance. It never bombards any other planet.</em></p>

<p align="center"><img src="docs/images/decision.jpg" width="680" alt="The Antimatter Bombardment decision on an authorised colony, with its tooltip"></p>

<p align="center"><em>The bombardment decisions on an authorised colony.</em></p>

## Bombardments

Every bombardment follows the normal bombardment rules. Bigger fleets work faster, planetary shields slow them down, and commander traits such as Surgical Bombardment change how many Pops die. Pops start dying once Devastation passes 25%. Each one does the usual bombardment damage: districts are wrecked into Ruined District blockers and buildings are ruined at random, though never the last two districts or the capital building. Nuclear and Antimatter Bombardments wreck faster and add blockers of their own on top.

- **Conventional Bombardment** (Limited) stops killing Pops once 1,100 or fewer remain, and continues until you end it.
- **Nuclear Bombardment** (Unrestricted, needs the Nuclear Missiles technology) devastates the planet faster and kills Pops twice as often. It leaves Radioactive Wasteland, City Ruins, and Bomb Crater blockers. When 50 Pops or fewer remain, the planet becomes a Tomb World.
- **Antimatter Bombardment** (Unrestricted, needs the Antimatter Missiles technology) kills Pops as often as Nuclear, wrecks fastest of all, and leaves Volcanic Crater and City Ruins blockers. When 50 Pops or fewer remain, the planet melts into a Molten World and the colony is lost.

Empires that grow bio-ships can't research missiles, so they can use Conventional Bombardment only. Domestic bombardments don't show bombardment explosions. Instead, the planet gets a modifier with the bombardment's name and icon.

<p align="center"><img src="docs/images/flavour_antimatter.jpg" width="680" alt="The Antimatter Bombardment modifier on a colony, with its tooltip"></p>

<p align="center"><em>The modifier on a colony under Antimatter Bombardment.</em></p>

<p align="center"><img src="docs/images/bombardment.jpg" alt="A colony under Conventional Bombardment, with Devastation rising and the End Conventional Bombardment decision"></p>

<p align="center"><em>A colony under Conventional Bombardment, with Devastation rising and the decision to end it.</em></p>

<p align="center">
<img src="docs/images/nuclear_ending.jpg" width="49%" alt="The message when a Nuclear Bombardment leaves a Tomb World">
<img src="docs/images/antimatter_ending.jpg" width="49%" alt="The message when an Antimatter Bombardment leaves a Molten World">
</p>

<p align="center"><em>The end of a Nuclear Bombardment and of an Antimatter Bombardment.</em></p>

## Superweapons

With the policy at Unrestricted, your Colossus can use the World Cracker, Global Pacifier, Neutron Sweep, Toxifier, or Devolution Beam on an authorised colony. An empire that has taken Become the Crisis or Galactic Hyperthermia can't, because vanilla would count the worlds towards its Menace. The Divine Enforcer, Deluge Machine, and Planet Smelter, which vanilla already lets you fire on your own colonies, and a Behemoth's Maw work as they do in vanilla, at any policy setting, but now cost Opinion, Trust, and Threat like the others. Your Stellar Cannon can fire on a system if every colony in it is yours and authorised, none of them is your capital, and no other empire has a fleet there. Each strike removes the authorisation from every colony it hits. Authorise them again before the next one.

<p align="center"><img src="docs/images/stellar_cannon.jpg" width="509" alt="The message after the Stellar Cannon fires on your own system"></p>

<p align="center"><em>A Stellar Cannon strike on your own system.</em></p>

## State of Fear

Turning your guns on your own people works, for a while. When a bombardment or strike kills at least 1,000 of your Pops, every world you own gains **State of Fear**: +1 Stability for each 400 dead, up to +10, for 2 years. A smaller atrocity can't extend a bigger State of Fear, and a message tells you which one you got.

<p align="center"><img src="docs/images/flavour_state_of_fear.jpg" width="680" alt="State of Fear in the empire's modifiers, with its tooltip"></p>

<p align="center"><em>State of Fear among the empire's modifiers.</em></p>

The memory lasts far longer than the fear. Each atrocity also adds to **Seeds of Dissent**, empire-wide, for every 100 dead:

- -0.25 Stability on every world, growing into **Open Dissent** past 4,000 dead, up to -20 in all at 8,000.
- +2.5% Egalitarian and Pacifist attraction, up to +100%.
- -1.25% approval for the Progressive and Prosperity factions (**Appalled by Atrocities**), up to -50%.

The fear doesn't last, and the worlds that hate you most remember first. Two years after each atrocity, every world where many Pops are Egalitarian or Pacifist gains **Local Dissent**: -10 Stability for each major atrocity (one remembered for 30 years or more) and -2.5 for each minor one, for as long as the memory lasts. A world where they are 15% of the Pops or fewer feels none of it, one at 40% feels it in full (up to -40), and one at 70% 1.7 times over. Until the last of it arrives, **Brewing Resentment** among the empire's modifiers warns you it is coming. Burn a core world and the dissenting half of your empire can be in open revolt within a few years.

The worse the act, the longer it is remembered:

| Remembered for | Atrocity |
|---|---|
| 40 years | World Cracker, Toxifier, Maw, Antimatter Bombardment |
| 30 years | Neutron Sweep, Devolution Beam, Deluge Machine, Planet Smelter, Nuclear Bombardment |
| 20 years | Conventional Bombardment, Global Pacifier, Stellar Cannon |

The Progressive and Prosperity factions also dislike the policy itself, which shows in their list of demands: -10 approval at Limited, -20 at Unrestricted.

Information control dulls all of it, Local Dissent included: Information Quarantine and Thought Enforcement by 25% each, Enhanced Surveillance and a Police State by 15%, and the Surveillance tenet and State Censorship (or Cyber Censorship) by 10%, to half at most. Seeds of Dissent and Open Dissent show the dulled amount, and their tooltips say by how much. Each source's own tooltip says its share.

Whatever you do, the dissent costs more Stability over its lifetime than the fear ever gives, even at the full halving. Fear can pull a world back from revolt today. The bill comes later.

Deluge Machine and Planet Smelter strikes on your own colonies, which vanilla allows for empires that allow purging, count too, and so does a Behemoth's Maw. The Divine Enforcer converts your people rather than killing them, so it doesn't. The exact counts are in [how it works](docs/BEHAVIOR.md#state-of-fear-and-dissent).

## What the galaxy thinks

Every empire you have contact with reacts, except Fanatic Xenophobes and genocidal empires such as Fanatic Purifiers. Your allies (federation members, defensive pact partners, subjects, and your overlord) take a heavier Opinion penalty and also lose Trust in you.

Each month of a bombardment costs the Opinion and Trust shown below. Opinion stops falling at the cap in brackets. The figures are for an ordinary empire. Egalitarian and Xenophile empires lose Opinion two to five times as fast, depending on how firmly they hold the ethic, down to the same caps.

| Bombardment | Other empires | Allies | Allies' Trust |
|---|---|---|---|
| Conventional Bombardment | -5 (-50) | -14 (-150) | -5 |
| Nuclear Bombardment | -10 (-120) | -35 (-400) | -10 |
| Antimatter Bombardment | -16 (-200) | -85 (-1,000) | -15 |

A superweapon strike costs the Opinion and Trust shown once, under its own name in each empire's Opinion breakdown. Repeated strikes stack up to the cap in brackets. A strike also adds the usual Threat for its weapon.

| Strike | Other empires | Allies | Allies' Trust | Threat |
|---|---|---|---|---|
| World Cracker, Maw | -200 (-1,000) | -1,000 (-1,500) | -100 | +3 |
| Stellar Cannon | -200 (-1,000) | -1,000 (-1,500) | -100 | none |
| Neutron Sweep, Toxifier, Devolution Beam | -120 (-600) | -400 (-1,500) | -100 | +3 |
| Deluge Machine, Planet Smelter | -90 (-450) | -300 (-1,500) | -100 | +3 |
| Divine Enforcer | -60 (-300) | -200 (-1,500) | -100 | +3 |
| Global Pacifier | none | none | none | +3 |

<p align="center"><img src="docs/images/opinion.jpg" width="680" alt="Another empire's Opinion breakdown, with a line for each atrocity against your own worlds"></p>

<p align="center"><em>How the rest of the galaxy remembers you.</em></p>

Opinion penalties fade at the usual rate. Setting Domestic Warfare to Limited or Unrestricted also breaks the Galactic Community's Rules of War resolutions: Independent Tribunals, Last Resort Doctrine, and Demobilization Initiative.

Unlike a vanilla bombardment, a domestic bombardment doesn't stop the colony from revolting. People bombed by their own government grow desperate.

## Compatibility

Domestic bombardments need no DLC, and the superweapons need their usual DLC. Like any mod that changes game files, it changes the game's checksum, so Ironman games won't earn achievements while it's on.

The mod overrides the Colossus and Stellar Cannon targeting rules, a few bombardment checks, and the Fanatic and Absolute Authoritarian ethics. If another mod changes the same rules or ethics, load order decides which version the game uses. A clash can only affect superweapon strikes on your own colonies, those bombardment checks, and those two ethics: you lose either the other mod's changes to them or the policy line in their list of unlocks. Otherwise, load order doesn't matter. Modders can find the full list of replaced files in [how it works](docs/BEHAVIOR.md#for-modders-replaced-vanilla-files).

To show the factions' dislike of the policy and how much information control dulls the dissent, the mod also replaces the Progressive and Prosperity factions' demand lists, the Information Quarantine, Thought Enforcement, and Enhanced Surveillance edicts, the Police State civic, the Surveillance tenet, the three Rules of War resolutions, and two vanilla texts. If another mod wins them, only those lines go missing: State of Fear and the dissent still work. Faction overhaul mods that replace the Progressive or Prosperity demand lists conflict with this mod: whichever loads last wins.

Nuclear and Antimatter Bombardment check for vanilla's Nuclear Missiles and Antimatter Missiles technologies. A tech overhaul mod that removes or renames those technologies leaves the decisions greyed out.

Removing the mod from a save in progress hasn't been tested.

### Proper 4K UI

[Proper 4K UI (x1.8) for UIOD](https://steamcommunity.com/sharedfiles/filedetails/?id=3846408463) enlarges vanilla's bombardment stance buttons, but it can't know about this mod's Domestic button, which stays at vanilla size. If you use it, also subscribe to the [Proper 4K UI patch](https://steamcommunity.com/sharedfiles/filedetails/?id=3851174434) and load it after both mods. It only swaps in an enlarged Domestic button. Its files are in [patches/proper-4k-ui](patches/proper-4k-ui).

## Help and development

Found a bug? [Open an issue](https://github.com/montybwolfe/stellaris-domestic-planetary-warfare/issues). Common questions are in [Help](SUPPORT.md), and the exact rules are in [how it works](docs/BEHAVIOR.md). See the [changelog](CHANGELOG.md) for what's new.

Released under the [MIT licence](LICENSE).
