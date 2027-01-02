# daev-code

Things I build in my spare time, mostly small tools and fixes for software I use. Each
project lives in its own repo with its own install instructions.

## WoW 1.12 addons

Small addons that fix or extend other people's addons. Each one is a separate addon, so the
original is never modified and keeps updating as usual.

| Addon | What it does | Extends |
|---|---|---|
| [PallyPowerNext](https://github.com/daev-code/PallyPowerNext) | A button that casts whichever PallyPower blessing is missing next | [PallyPowerTW](https://github.com/ShikawaLePaladin/PallyPowerTW) or [Aegis: RallyPower](https://github.com/Torchlite-bit/Aegis_RallyPower) |
| [pfUIBarOpacity](https://github.com/daev-code/pfUIBarOpacity) | Fades pfUI's action bars out of combat, per bar | [pfUI](https://github.com/brues-code/pfUI) |
| [RinseCombatOpacity](https://github.com/daev-code/RinseCombatOpacity) | Gives Rinse a separate opacity for combat | [Rinse](https://github.com/Otari98/Rinse) |
| [ShaguDPSOpacity](https://github.com/daev-code/ShaguDPSOpacity) | Fades ShaguDPS windows out of combat | [ShaguDPS](https://github.com/shagu/ShaguDPS) |
| [BagshuiEmptyBag](https://github.com/daev-code/BagshuiEmptyBag) | Empties a bag into your other bags, or compacts them | [Bagshui](https://github.com/absir/Bagshui) |
| [BagshuiTooltipFix](https://github.com/daev-code/BagshuiTooltipFix) | Stops item tooltips jumping between two items | [Bagshui](https://github.com/absir/Bagshui) |

## Addons for the WoW Forever client

Tested with 1.12-style classes and content; other versions of the game may differ. Not tested on
Blizzard's servers.

| Addon | What it does | Extends |
|---|---|---|
| [PaladinButton](https://github.com/daev-code/PaladinButton) | One attack key for paladin tanks, where Judgement uses up the seal | - |
| [PallyPowerNextForever](https://github.com/daev-code/PallyPowerNextForever) | A button that casts whichever blessing is missing next | [Aegis_RallyPower-Forever](https://github.com/daev-code/Aegis_RallyPower-Forever) |
| [BagshuiEmptyBagForever](https://github.com/daev-code/BagshuiEmptyBagForever) | Empties a bag into your other bags, or compacts them | [Bagshui (Forever port)](https://octowow.st/git/nubolfogef/Bagshui) |
| [pfUIBarOpacityForever](https://github.com/daev-code/pfUIBarOpacityForever) | Fades the action bars out of combat, per bar | - |

### Modified forks of other people's addons for the WoW Forever client

Changed or ported versions, mostly quick fixes for my own use. I don't necessarily intend to
maintain them, so please prefer the original where it works for you. Each readme says who made the
addon, which commit it started from and what's different.

| Addon | What it does | My main changes | Based on |
|---|---|---|---|
| [Aegis_RallyPower](https://github.com/daev-code/Aegis_RallyPower-Forever) | Blessing, buff and assignment manager for raids | Working blessing keys, no false "missing" in combat, 1.12-only options removed | [gtmahmoud/Aegis_RallyPower-OctoForever](https://github.com/gtmahmoud/Aegis_RallyPower-OctoForever) |
| [Atlas-CFM](https://github.com/daev-code/Atlas-CFM) | Maps, loot tables and quests | No freeze after login, custom dungeons and items shown | [praxis's version](https://octowow.st/git/praxis/Atlas-CFM) of [byCFM2/Atlas-CFM](https://github.com/byCFM2/Atlas-CFM) |
| [auxForever](https://github.com/daev-code/auxForever) | Auction house: search, post in stacks, sniper | Posting in stacks, prices per item and stack, totals, vendor mode in the sniper | [Microchip's version](https://octowow.st/git/Microchip/auxForever) |
| [Cursive](https://github.com/daev-code/Cursive) | Your debuffs on several enemies at once | Picks enemies the way the 1.12 version does | [Microchip's version](https://octowow.st/git/Microchip/Cursive) |
| [Decursive](https://github.com/daev-code/Decursive-Forever) | Shows who needs dispelling | No "version expired" popup | [praxis's version](https://octowow.st/git/praxis/Decursive) of [2072/Decursive](https://github.com/2072/Decursive) |
| [InstanceTimers](https://github.com/daev-code/InstanceTimers) | Keeps track of the five instances per hour | Ported from 1.12, with a window and minimap button | [MarcelineVQ/InstanceTimers](https://github.com/MarcelineVQ/InstanceTimers) |
| [ItemRack](https://github.com/daev-code/ItemRack-Forever) | Equipment sets and events | Sets and script events from the 1.12 version work | [EfkaBz/ItemRack-Forever](https://github.com/EfkaBz/ItemRack-Forever) |
| [LazyPig](https://github.com/daev-code/LazyPig-Forever) | Automatic loot rolls, quests, vendors and invitations | Closer to the 1.12 version, fast loot with the interact key, new window | [hgrem4ke's version](https://github.com/hgrem4ke/octowow-addon-LazyPig-forever) of [obs1deus/obsideus_lazypig](https://github.com/obs1deus/obsideus_lazypig) |
| [OctoMail](https://github.com/daev-code/OctoMail) | Takes auction mail, keeps a mail log | Ported from 1.12, mostly new code, never deletes mail, bigger log | [gralle1981/OctoMail](https://github.com/gralle1981/OctoMail) |
| [oRA2](https://github.com/daev-code/oRA2) | Raid tools that also talk to the 1.12 version | Rewritten from the 1.12 version, everything in one window | [xorann/oRA2](https://github.com/xorann/oRA2) |
| [shootyepgp](https://github.com/daev-code/shootyepgp) | Shows a guild's EPGP points, read-only | Ported from 1.12, read-only, everything in one window | [gralle1981/shootyepgp](https://github.com/gralle1981/shootyepgp) |
| [TradeReporter](https://github.com/daev-code/TradeReporter) | Says in chat what was traded | Adapted to the Forever client, correct when an offer changes late | [madamsmall/TradeReporter](https://github.com/madamsmall/TradeReporter) |

## WoW 1.12 client DLLs

DLLs that the client loads at startup through `dlls.txt`. They change how the client runs,
not the game itself.

| DLL | What it does |
|---|---|
| [SVWriteBuffer](https://github.com/daev-code/SVWriteBuffer) | Makes `/reload` and logout faster by saving each addon's SavedVariables in one write |

## Feedback

Found a bug or want something changed in one of my own projects? Open an issue or a pull request on
that project's repo. For the changed or ported versions of other people's addons, please go to the
original: each repo's `CONTRIBUTING.md` links to it.
