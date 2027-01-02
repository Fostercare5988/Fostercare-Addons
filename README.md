# Fostercare's WoW Addons

Addons for **World of Warcraft 1.12.1** (build 5875, Interface 11200). Every
maintained addon needs [ClassicAPI](https://github.com/brues-code/ClassicAPI);
a few also need [SuperWoW](https://github.com/balakethelock/SuperWoW),
[NamPower](https://github.com/brues-code/nampower) or
[UnitXP SP3](https://github.com/brues-code/UnitXP_SP3) and say so in their README.
Each public repository has a release zip to extract into `Interface/AddOns`.

I start the game with my own version of
[VanillaFixes](#vanillafixes), and run it with
[DXVK](https://github.com/doitsujin/dxvk), which draws its graphics through
Vulkan. No addon here needs DXVK. [WoW DLL updates](#wow-dll-updates) keeps all of
these DLLs up to date.

They are written for ClassicAPI, do work only when something changes, and keep
their settings in **Game Menu > AddOn Options**.

## VanillaFixes

[**VanillaFixes**](https://github.com/Fostercare5988/VanillaFixes) is a launcher, not an
addon: start the game with it instead of `WoW.exe`. It makes the game run smoothly
on Windows 11 and loads the DLLs these addons need, listed in `dlls.txt`. It is a new
version of [hannesmann's VanillaFixes](https://github.com/hannesmann/vanillafixes).
[Download](https://github.com/Fostercare5988/VanillaFixes/releases/latest/download/VanillaFixes.zip)

## WoW DLL updates

[**WoW DLL updates**](https://github.com/Fostercare5988/WoW-DLL-Updates) is a small
Windows program, not an addon: it keeps the DLLs in `dlls.txt` at their makers' latest
releases. It looks every hour, installs what is new when you close the game, and can
bring back the version before. It needs [Python](https://www.python.org/downloads/).
[Download](https://github.com/Fostercare5988/WoW-DLL-Updates/releases/latest/download/WoW-DLL-Updates.zip)

## Addons

| Addon | What it does | Settings |
| --- | --- | --- |
| [**!ErrorLog**](https://github.com/Fostercare5988/ErrorLog) | Saves every Lua error without pop-ups and finds what makes the game stutter, with each addon's cost; a minimap button for the errors and the report. | `/err`, `/lag` |
| [**ActionBars**](https://github.com/Fostercare5988/ActionBars) | Modern action bars on the same slots and keys, up to 10 extra bars for spells, items, macros and equipment sets, and named profiles of every bar, with a minimap button to load, save and delete them. Replaces ActionBarProfiles. | `/ab` |
| [**Auras**](https://github.com/Fostercare5988/Auras) | Watched auras, a light WeakAuras: your chosen buffs and your target's debuffs and buffs, each its own icon with the time left; Only mine; a warning pulse and sound; a buff's cooldown after it ends; a minimap button for the list and placing. | `/auras` |
| [**AutoLazy**](https://github.com/Fostercare5988/AutoLazy) | Auto-rolls farm items, accepts bind-on-pickup, hides roll spam, Shift turns in and accepts quests and opens an NPC's only chat option, and gathers the minimap buttons into one tray. | `/al` |
| [**AutoPVP**](https://github.com/Fostercare5988/AutoPVP) | Battlegrounds, arenas and open-world PvP in one addon, with its own settings for each place: queues, objective timers, the enemy team with casts and cooldowns, flag carriers, stealth warnings and a minimap button with a queue menu. Replaces AutoBG and AutoArena. | `/autopvp` |
| [**Bags**](https://github.com/Fostercare5988/Bags) | One window for your bags and one for the bank: search, sort, free space, quality borders, quest marks, new-item glow, poison badges on weapons and your other characters' bags; hide a bag's slots with a shift-click; columns, size and opacity to choose; a minimap button that opens your bags and counts free slots. Replaces Bagnon. | `/bags` |
| [**BattleText**](https://github.com/Fostercare5988/BattleText) | Your fight as text that scrolls up beside your character: hits on you, your hits, notices and alerts. Every kind of line your way (text, colour, size, area, sound), areas of your own, triggers you make, loot and money, cooldowns ready, and profiles you can move between accounts. | `/bt` |
| [**Brainwasher**](https://github.com/Fostercare5988/Brainwasher) | Named talent specs at the Goblin Brainwashing Device, with an ActionBars profile per spec. | nothing to set |
| [**GearRack**](https://github.com/Fostercare5988/GearRack) | Gear sets that the game swaps, sets that put themselves on (mounting, a stance, a city, a battleground, the target's type), a trinket queue and two small bars of the gear you wear. | `/gr` |
| [**Mail**](https://github.com/Fostercare5988/Mail) | Opens all mail in one click, takes, returns or deletes the mails you tick, sends many items at once and completes recipient names. | nothing to set |
| [**Nameplates**](https://github.com/Fostercare5988/Nameplates) | The game's own nameplates made readable: plate size, class colours, health, your target, raid marks, your debuffs and crowd control, cast bars and enemy cooldowns; a minimap button to switch plates and parts. | `/fnp` |
| [**Pickpocket**](https://github.com/Fostercare5988/Pickpocket) | Rogues: one key picks the pocket of every humanoid in reach while you are in stealth, one after the other, and takes the loot. | key binding, `/pickpocket` |
| [**RaidFrames**](https://github.com/Fostercare5988/RaidFrames) | One clean grid for party and raid, set up per place (party, raid, battlegrounds, Alterac Valley, arenas, each with its own settings, sizes and spot): click targeting, health under the name, range, a dispel border, attackers as a strip or a count, your target outlined, Res when a resurrection is on its way, heals being cast at each member, ready-check marks, your heals over time, crowd control in a larger icon, big defensives, the debuffs you can remove first and missing buffs out of combat; previews per place; a minimap button with this place's preview and a ready check. | `/fraid` |
| [**RareFinder**](https://github.com/Fostercare5988/RareFinder) | Shows every rare creature around you, and those with a quest drop, on a card with the distance, an arrow to it and its respawn time, with a horn you can switch off; a minimap button lists the zone's rares, when you last saw each and when the ones you killed are back. | `/rares` |
| [**Restock**](https://github.com/Fostercare5988/Restock) | Buys the reagents for the poisons you carry, and Flash Powder, when you open a vendor; a minimap button shows what you carry against each target. Replaces EasyPoisons. | `/restock` |
| [**ThreatMeter**](https://github.com/Fostercare5988/ThreatMeter) | Everyone's threat on your target in a group fight, how much more pulls aggro, and a warning before you do; a minimap button turns it on and off. | `/tm` |
| [**Tweaks**](https://github.com/Fostercare5988/Tweaks) | Item tooltips (sell prices, compare, quality borders), Sell Junk, chat, the minimap, the world map and Auto Stance, with a minimap button for the everyday switches. | `/ft` |
| [**UnitFrames**](https://github.com/Fostercare5988/UnitFrames) | Blizzard's player, target and pet frames: class colours, exact numbers, cast bars, energy ticks, auras under the frames, the top-right buffs and weapon enchants; a minimap button for the everyday switches. | `/ffr` |

## Maintained by others

Installed and in use. Their makers keep them up to date, so I don't change them.

| Addon | What it does | Get it |
| --- | --- | --- |
| [**AtlasLoot**](https://github.com/Otari98/AtlasLoot) by Otari | Shows the loot of dungeon and raid bosses and other sources. Rename the extracted folder to `AtlasLoot`. | [Download](https://github.com/Otari98/AtlasLoot/archive/refs/heads/main.zip) |
| [**aux**](https://git.duciel.dev/duciel/aux-addon-ClassicAPI) by duciel | Auction house: searches every page at once, saved searches, posting with stacks and prices worked out for you, your auctions and bids, and price history in tooltips. Rename the extracted folder to `aux-addon`. | [Download](https://git.duciel.dev/duciel/aux-addon-ClassicAPI/archive/master.zip) |
| [**BigWigs**](https://git.duciel.dev/duciel/Bigwigs) by duciel | Boss mod for dungeons and raids on OctoWoW: warnings and timer bars for what a boss does next. Rename the extracted folder to `BigWigs`, run `tools\link-lod-addons.bat` in it once and restart the game. | [Download](https://git.duciel.dev/duciel/Bigwigs/archive/main.zip) |
| [**pfQuest-Octo**](https://octowow.st/git/OEVG/pfQuest-Octo) by OEVG | Quest helper for OctoWoW: quest givers, objectives and turn-ins on the map and minimap, an arrow to your next objective, a quest tracker and a searchable database. One addon in two folders, `pfQuest` and `pfQuest-turtle`. | [Download](https://octowow.st/git/OEVG/pfQuest-Octo/archive/main.zip) |
| [**shootyepgp**](https://github.com/bdot89/shootyepgp) by bdot89 | EPGP loot system for guilds: standings, bids, loot and point history, raids, standby and officer tools in one window. Rename the extracted folder to `shootyepgp`. | [Download](https://github.com/bdot89/shootyepgp/archive/refs/heads/main.zip) |
| [**SuperAPI**](https://github.com/balakethelock/SuperAPI) by balakethelock | Companion addon for SuperWoW: a minimap button for its settings, such as autoloot, field of view and sound. Rename the extracted folder to `SuperAPI`. | [Download](https://github.com/balakethelock/SuperAPI/archive/refs/heads/master.zip) |

## Engineering

[VanillaForge](https://github.com/Fostercare5988/VanillaForge-Addon-Engineering)
holds the engineering guidance, API references and tools behind these
addons. They are built for the latest releases of [ClassicAPI](https://github.com/brues-code/ClassicAPI),
[SuperWoW](https://github.com/balakethelock/SuperWoW),
[NamPower](https://github.com/brues-code/nampower) and
[UnitXP SP3](https://github.com/brues-code/UnitXP_SP3), pinned in one place:
[UPSTREAM_VERSIONS.json](https://github.com/Fostercare5988/VanillaForge-Addon-Engineering/blob/main/UPSTREAM_VERSIONS.json).

This repository is only the overview: each addon keeps its source, history and
downloads in its own repository.
