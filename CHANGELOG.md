# Changelog

## 1.1.4 (2026-12-06)

- **Nuclear and Antimatter Bombardments** now leave their Radioactive Wastelands, City Ruins, Bomb Craters, and Volcanic Craters on fully built worlds too. They used to wait for two free districts, which a built-up world never has, so only Ruined Districts appeared. Now each replaces a Ruined District where there is one, and otherwise takes a free slot or wrecks a built district, as collateral damage does. A planet holds at most five Volcanic Craters, as with Seismic Bombing, and an infernal empire, whose craters would produce Unity, gets City Ruins instead.
- Bombardments now count ships' orbital bombardment bonuses up to +300%. They used to stop at +100% (and +50% planet damage), so a fleet with bombardment computers under an Annihilator commander did about half the damage it should.
- Information Quarantine and the Police State no longer appear twice in the empire's modifiers. Information control is now folded into Seeds of Dissent, Open Dissent, and Appalled by Atrocities, which show the dulled amount. The Seeds of Dissent and Open Dissent tooltips list how much each source takes off, and each source still says its share in its own tooltip. Appalled by Atrocities is now rounded once rather than per source, so it can be one step (1.25%) stronger than before.
- Past 4,000 dead, **Open Dissent** now replaces Seeds of Dissent and carries all of it, rather than both showing at once. The numbers are unchanged.
- The descriptions of State of Fear, Seeds of Dissent, Local Dissent, and Brewing Resentment are now short. The rules behind them are on the Workshop page and in the README.
- An empire whose alliance with you began or ended partway through a bombardment used to show two Opinion lines with the same name. It now keeps adding to the line it already has.
- A bombardment now always sends a **Bombardment Halted** message when the policy or ethics stop it. It now also stops, with its own message, when the colony becomes your capital, and the new capital loses its authorisation.
- An empire that no longer qualifies (its ethics changed, or an AI took it over) has the policy set back to Outlawed, so it isn't left in breach of the Rules of War.
- When Independent Tribunals passes, an empire in breach through Domestic Warfare alone now gets the usual choice to comply or stay in breach. Complying, there or in the Galactic Community's regular letter about a breach, now sets Domestic Warfare to Outlawed. It used to leave the empire in breach.
- Your overlord now counts as an ally for Opinion and Trust, as your subjects already did.
- **Authorize Domestic Strikes** now names only the superweapons you have.
- The greyed-out Nuclear and Antimatter Bombardment decisions now say which worlds they can't be used on.
- A Molten World ending no longer leaves a record of the authorisation behind, or Devastation on the empty world that kept creeping up.
- A Tomb World ending no longer shows a blank, unnamed planetary feature until the game is next loaded.
- Wording fixes on the Workshop page, README, and support page.

## 1.1.3 (2026-12-06)

- **Nomadic Empires** no longer see the Domestic Warfare policy at all, as vanilla hides Appropriation and Border Policy from them, rather than a greyed-out one. It appears once the empire settles.
- The Authoritarian ethics' line about the policy is back to its 1.1.1 wording and no longer shows to Nomadic Empires.
- The information-control lines on Thought Enforcement, the Police State civic and State Censorship now show only to empires that use or can use the mod, as the other edicts' and the tenet's already did.

## 1.1.2 (2026-12-06)

- **Nomadic Empires** can no longer set Domestic Warfare to Limited or Unrestricted: their Pops live on arkships, not on worlds. An empire that settles qualifies from then on. The Authoritarian ethic tooltip and the policy's tooltip say so.

## 1.1.1 Local Dissent (2026-12-06)

- New **Local Dissent**: two years after each atrocity, worlds where many Pops are Egalitarian or Pacifist lose stability, -10 for each major atrocity and -2.5 for each minor one, up to -40, for as long as the memory lasts. None at 15% of a world's Pops or fewer, in full at 40%, 1.7 times over at 70%. Information control dulls it. Burning a core world can now push the dissenting half of an empire into revolt within a few years.
- New **Brewing Resentment** among the empire's modifiers, while Local Dissent is still to come.
- State of Fear now gives +1 stability for each 400 dead (was 1,000), still up to +10 for 2 years. An atrocity still needs at least 1,000 dead to count.
- Seeds of Dissent now grows by one unit for each 100 dead (was 1,000), with no limit for one atrocity (was 10,000 dead): it fills at 4,000 dead and Open Dissent at 8,000.
- New screenshots, taken with the vanilla interface.

## 1.1.0 State of Fear (2026-12-06)

- New **State of Fear**: an atrocity on your own worlds that kills at least 1,000 Pops gives +1 stability on every world for each 1,000 dead, up to +10, for 2 years. A message tells you when it starts.
- New **Seeds of Dissent**, **Open Dissent** and **Appalled by Atrocities**: lasting stability loss, Egalitarian and Pacifist attraction, and lower Progressive and Prosperity approval, remembered for 20 to 40 years by how terrible the act was. Over its lifetime the dissent always costs more stability than the fear gives.
- Information Quarantine, Thought Enforcement, Enhanced Surveillance, the Police State civic, the Surveillance tenet and State Censorship dull the dissent, to half at most. Each shows as its own line in the breakdowns and in its own tooltip.
- The Progressive and Prosperity factions dislike the Domestic Warfare policy: -10 approval at Limited, -20 at Unrestricted, shown in their demands.
- Deluge Machine, Planet Smelter and Maw strikes on your own colonies count towards State of Fear.
- **Authorize Domestic Strikes** now costs 50 Influence.
- **Nuclear Bombardment** needs the Nuclear Missiles technology and **Antimatter Bombardment** needs Antimatter Missiles. Empires that grow bio-ships can't research missiles, so they can use Conventional Bombardment only.
- Pacifist empires can no longer set the policy above Outlawed.
- Every superweapon fired on your own colony now has its own line in other empires' Opinion: the Toxifier (which kills every Pop, so it now costs as much as the Neutron Sweep instead of Threat only), Devolution Beam, Deluge Machine, Planet Smelter, Divine Enforcer and a Behemoth's Maw join the World Cracker, Neutron Sweep and Stellar Cannon. Each also adds its weapon's usual Threat and shows a message, though vanilla shows some of them only the first time.
- Bombing runs are now called bombardments: **Conventional Bombardment** (was Bombing Run), **Nuclear Bombardment** and **Antimatter Bombardment**, everywhere in the game and the descriptions. Saves from 1.0 keep their strike authorisations and the policy setting; a bombardment under way stops.
- The mod now also replaces the Progressive and Prosperity demand lists, the Rules of War resolutions, two edicts, a civic, a tenet and three texts (see Compatibility in the README). Faction overhaul mods that replace the same demand lists conflict.

## 1.0.3 (2026-12-06)

- New **Proper 4K UI patch**, a separate Workshop item for players of Proper 4K UI (x1.8) for UIOD. It enlarges the Domestic stance button to match the other stance buttons. Load it after both mods.
- The Domestic Warfare policy now shows in the Fanatic and Absolute Authoritarian ethics' list of unlocks, like vanilla's own unlocks, instead of as a line in their descriptions. The mod now overrides those two ethics, so a mod that also changes them depends on load order (see Compatibility in the README). Manual installs: delete the old folder before unzipping this version.
- The Limited Domestic Warfare policy now says it allows the 'Domestic' orbital bombardment stance, as vanilla's bombardment policies do.
- Bombardments no longer log an error on colonies whose only building is the capital.

## 1.0.2 (2026-12-05)

- The Domestic Warfare policy's requirement tooltip now names Absolute Authoritarian as well as Fanatic Authoritarian.

## 1.0.1 (2026-12-05)

- The Authoritarian ethic descriptions now say player-controlled empires.
- New Workshop preview image.

## 1.0.0 (2026-12-05)

First release. Changes the game checksum, so Ironman games won't earn achievements while it's on.

- **Domestic Warfare** policy (Military) for player-controlled empires with Fanatic or Absolute Authoritarian ethics: Outlawed, Limited, or Unrestricted.
- **Authorize Domestic Strikes** and **Revoke Strike Authorization** planet decisions. The capital can never be targeted.
- **Domestic** bombardment stance and three bombardments on authorised colonies, using vanilla's bombardment numbers:
  - Conventional Bombardment: up to 100% Devastation and ruined districts, never below 1,100 Pops.
  - Nuclear Bombardment: Radioactive Wasteland, City Ruins, and Bomb Crater blockers, ending in a Tomb World.
  - Antimatter Bombardment: Volcanic Crater and City Ruins blockers, ending in a Molten World.
- Colossus (World Cracker, Global Pacifier, Neutron Sweep, Toxifier, and Devolution Beam) and Stellar Cannon strikes on your own authorised colonies.
- Opinion penalties from every empire in contact, heavier penalties and lost Trust from allies, and the usual Threat for Colossus strikes. Limited and Unrestricted breach the Galactic Community's Rules of War resolutions.
- As in a normal bombardment, buildings can be ruined as well as districts, commander traits apply, and Pops can't be resettled from the planet or sent to it as refugees.
- A colony under domestic bombardment can still revolt. People bombed by their own government grow desperate.
- The AI never uses any of it.
