# Fostercare's WoW Addons

Addons for **World of Warcraft 1.12.1** (build 5875, Interface 11200). Every
maintained addon needs [ClassicAPI](https://github.com/brues-code/ClassicAPI);
a few also need [SuperWoW](https://github.com/balakethelock/SuperWoW),
[NamPower](https://github.com/brues-code/nampower) or
[UnitXP SP3](https://github.com/brues-code/UnitXP_SP3) and say so in their README.
Each public repository has a release zip to extract into `Interface/AddOns`.

I also run the game with [DXVK](https://github.com/doitsujin/dxvk), which draws
its graphics through Vulkan. No addon here needs it.

The addons are being rebuilt one by one: written new for ClassicAPI, waking
only when something changes, with their settings on a page in **Game Menu >
AddOn Options**. Sixteen are done; one still runs its older code.

## Rebuilt for ClassicAPI

| Addon | What it does | Settings |
| --- | --- | --- |
| [**ActionBars**](https://github.com/Fostercare5988/ActionBars) | Modern action bars on the same slots and keys, up to 10 extra bars for spells, items, macros and equipment sets, and named profiles of every bar, with a minimap button to load, save and delete them. Replaces ActionBarProfiles. | `/ab` |
| [**Auras**](https://github.com/Fostercare5988/Auras) | Watched auras, a light WeakAuras: your chosen buffs and your target's debuffs and buffs, each its own icon with the time left; Only mine; a warning pulse and sound; a buff's cooldown after it ends; a minimap button for the list and placing. | `/auras` |
| [**AutoArena**](https://github.com/Fostercare5988/AutoArena) | The other team in an arena, found before the gates open: class-coloured health, casts, PvP trinket and racial cooldowns, and who targets whom; a minimap button for the frame, preview and alerts. Split out of AutoBG. | `/aa` |
| [**AutoBG**](https://github.com/Fostercare5988/AutoBG) | Battleground queues and re-queues, objective timers, the Arathi Basin estimate, Warsong flag carriers, enemy frames, flag and stealth warnings, an open-world enemy list, and a minimap button with a queue menu. | `/abg` |
| [**AutoLazy**](https://github.com/Fostercare5988/AutoLazy) | Auto-rolls farm items, accepts bind-on-pickup, hides roll spam, Shift turns in quests, and gathers the minimap buttons into one tray. | `/al` |
| [**Bags**](https://github.com/Fostercare5988/Bags) | One window for your bags and one for the bank: search, sort, free space, quality borders, new-item glow, poison badges on weapons and your other characters' bags; columns and size to choose; a minimap button that opens your bags and counts free slots. Replaces Bagnon. | `/bags` |
| [**BattleText**](https://github.com/Fostercare5988/BattleText) | Your fight as text that scrolls up beside your character: hits on you, your hits, notices and short alerts, with size, font, speed and every kind of line to choose, cooldown-ready notices and a minimap button. | `/bt` |
| [**Brainwasher**](https://github.com/Fostercare5988/Brainwasher) | Named talent specs at the Goblin Brainwashing Device, with an ActionBars profile per spec. | nothing to set |
| [**GearRack**](https://github.com/Fostercare5988/GearRack) | Gear sets that the game swaps, sets that put themselves on (mounting, a stance, a city, a battleground, the target's type), a trinket queue and two small bars of the gear you wear. | `/gr` |
| [**Mail**](https://github.com/Fostercare5988/Mail) | Opens all mail in one click, sends many items at once and completes recipient names. | nothing to set |
| [**Nameplates**](https://github.com/Fostercare5988/Nameplates) | The game's own nameplates made readable: plate size, class colours, health, your target, raid marks, your debuffs and crowd control, cast bars and enemy cooldowns; a minimap button to switch plates and parts. | `/fnp` |
| [**RaidFrames**](https://github.com/Fostercare5988/RaidFrames) | One clean grid for party and raid: click targeting, health under the name, range, a dispel border, an aggro strip from every enemy in view, your own buffs and the debuffs you can remove first, party and raid previews; a minimap button with the previews and a ready check. | `/fraid` |
| [**Restock**](https://github.com/Fostercare5988/Restock) | Buys the reagents for the poisons you carry, and Flash Powder, when you open a vendor; a minimap button shows what you carry against each target. Replaces EasyPoisons. | `/restock` |
| [**ThreatMeter**](https://github.com/Fostercare5988/ThreatMeter) | Everyone's threat on your target in a group fight, how much more pulls aggro, and a warning before you do; a minimap button turns it on and off. | `/tm` |
| [**Tweaks**](https://github.com/Fostercare5988/Tweaks) | Item tooltips (sell prices, compare, quality borders), Sell Junk, chat, the minimap, the world map and Auto Stance, with a minimap button for the everyday switches. | `/ft` |
| [**UnitFrames**](https://github.com/Fostercare5988/UnitFrames) | Blizzard's player, target and pet frames: class colours, exact numbers, cast bars, energy ticks, auras under the frames, the top-right buffs and weapon enchants; a minimap button for the everyday switches. | `/ffr` |

## Waiting for their rebuild

They work and need ClassicAPI, but still run their older code.

| Addon | What it does |
| --- | --- |
| [**!ErrorLog**](https://github.com/Fostercare5988/ErrorLog) | Catches every Lua error in a copyable window and finds what makes the game stutter or freeze (`/err`, `/lag`, `/trace`); a minimap button counts new errors. |

## Ignored for now

Installed and in use, but not worked on.

| Addon | What it does |
| --- | --- |
| [**SuperAPI**](https://github.com/Fostercare5988/SuperAPI) (private) | Companion addon for the SuperWoW extension. |
| [**UnitXP_SP3_Addon**](https://github.com/Fostercare5988/UnitXP_SP3_Addon) (private) | Settings menu for the UnitXP SP3 extension. |

Private repositories are customized for one setup and are not meant for general use.

## Engineering

[VanillaForge](https://github.com/Fostercare5988/VanillaForge-Addon-Engineering)
holds the engineering guidance, API references, tests and tools behind these
addons. They are built and tested against the latest releases of [ClassicAPI](https://github.com/brues-code/ClassicAPI),
[SuperWoW](https://github.com/balakethelock/SuperWoW),
[NamPower](https://github.com/brues-code/nampower) and
[UnitXP SP3](https://github.com/brues-code/UnitXP_SP3), pinned in one place:
[UPSTREAM_VERSIONS.json](https://github.com/Fostercare5988/VanillaForge-Addon-Engineering/blob/main/UPSTREAM_VERSIONS.json).

This repository is only the overview: each addon keeps its source, history and
downloads in its own repository.
