<!-- export-addons-octowow -->
# RollFor — OctoWoW Forever

RollFor runs item rolls in a raid or group: it announces the item, collects rolls, handles soft reserves and helps the master looter award the loot.

Target client: OctoWoW Forever (interface 16001).

## How it works

1. When loot drops, the addon shows its own loot frame and can announce the dropped items.
2. The master looter starts a roll with `/rf`. Players use `/roll`: by default **100** is main spec and **99** off spec.
3. RollFor tracks the rolls for the given time, rerolls ties and announces the winner.
4. The item is awarded through master loot (or remembered for trading), and awards are recorded.

### Soft reserves
Data exported from [softres.it](https://softres.it) or RaidRes is imported with `/sr`. Only players who reserved an item then roll for it, and the addon checks who has not reserved yet.

### Automation
Options include auto-loot, auto raid-roll, round-robin distribution, automatic master loot, group loot handling, a master loot warning and resistance bonus rolls.

## Commands

| Command | Effect |
|---|---|
| `/rf` | Options window |
| `/rf <item> [seconds]` | Roll for an item (soft reserves apply) |
| `/arf <item> [seconds]` | Roll ignoring soft reserves |
| `/rr <item>` | Raid roll (random winner) |
| `/irr <item>` | Instant raid roll |
| `/htr` | Announce how to roll |
| `/cr` / `/fr` | Cancel / finish the current roll |
| `/sr` | Soft reserve window |
| `/rfreset announce` | Reset the dropped loot announcement |
| `/rf config ...` | Settings (for example `config ms <value>`, `config minimap`) |

## Installation

1. On GitHub, use **Code → Download ZIP** and unzip it.
2. Copy `rollfor` into `_forever_\Interface\AddOns` inside your game folder.
3. Restart the game completely (a `/reload` is not enough for new files).

## Credits

Obszczymucha — version 4.9.31.

## Licence

No global licence file ships with the addon.

See [CHANGELOG.md](CHANGELOG.md) for the history of this repository.
