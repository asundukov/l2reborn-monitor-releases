# Reborn Monitor changelog

What each release of [Reborn Monitor](https://l2reborn.tools/monitor) changed, newest first.
Download: [latest release](https://github.com/asundukov/l2reborn-monitor-releases/releases/latest).

## 2.0.0-beta.1 (2026-12-30)

### Sessions

- Divide a session in two on its timeline: press the button beside "+", then click the moment the
  new one begins. EXP, loot and supplies fall on their side. The parts cannot be joined again.
- A finished session keeps the supply prices it ended with, so its income no longer moves with the
  market. Sessions finished before this update are given today's prices once.
- Under the timeline of a session in a party every member has a bar that shows when they were in it.

### Character

- The Character page lists what your character wears, the weapon first, with its enchant level.

### PvP

- A fight shows the class and weapon of the other players, and their visible gear in the tooltip.
  Fights recorded before this update do not have them.
- Shots have a filter of their own in the fight's log, off until you press it.
- The log names potions, scrolls, shots and debuffs as players know them: "uses Haste Potion", not
  "casts Quick step potion".
- The fight map keeps the ground on a steep slope, and no longer paints water over dry land.

### Site account

- The logs of your PvP fights go to your account on l2reborn.tools, those already recorded too. The
  fight's page there shows the log and a map with a replay.
- So do the maps of your farm sessions, the newest 500 of a character, recorded ones too. The
  session's page there shows your route, a heat map, kills, deaths and valuable loot, with a replay.
  Only your account sees that map.
- The daily counts of the application's use now include the local MCP server: how long it ran and
  how often each tool was called, never what was asked or answered.

### Market and wealth

- The line under the market's lists says how many stores of other players your walk gave and how to
  get more, and the globe of such a store says until when it stays.
- Wealth is valued at the site's market prices, and at your own where the site has none.
- One small cheap store no longer pulls an item's market price down.

### Privacy

- The privacy policy on l2reborn.tools changed on 30 December. The log of a fight names everybody in
  it or near it, your party too, with their class, gear and places. The map of a session has your
  route, kills, deaths and loot with their times, and nothing of other players. What is uploaded
  about a store now includes whether its merchant is offline.

## 2.0.0-alpha.5 (2026-12-25)

### AI agents

- The local MCP server names every mob as the game does and also finds it by its former name.

### Privacy

- The privacy policy on l2reborn.tools changed on 25 December: it no longer describes deleting a
  character's data, which the application does not offer. Deleting a session works as before.

## 2.0.0-alpha.4 (2026-12-24)

### Getting started

- Until your first character appears, the Character page shows the first steps: let the monitor read
  the game, log in, link your site account. When something goes wrong, the reason and the button
  that helps are there too.

### Navigation

- An entry turns green with a dot while something goes on there: Sessions during a session, Market
  for 5 minutes after you open a store, PvP during a fight and for 5 minutes after it.

### Market

- Until an account is linked, the page says what linking gives and offers it.
- When the chosen period hides stores other players found, the page says how many and shows them
  with a click.
- Enchanted items in other players' stores show their enchant level and are priced apart from plain
  ones, here and on the site. Stores seen before the update stay as they were.
- A trader who changes the kind of its store no longer stands in the lists with the old one too.
- Package sales you open also go to the site, where they count in the prices of armor sets.
- Opening the world map in the game sends the castles' owners and taxes to the site, which shows them.
- An amount in the trade log is left out when it is not known, instead of coming out wrong.
- The base price in an item's tooltip is now what the server's NPC shops ask before tax. It was
  1.6 to 3.4 times too high for a pet's weapons and armor, and too low for many materials.

### Character

- On the live map a player or a mob keeps walking when the game repeats where it is.
- A pet's collar or flute is not shown with an enchant level.

### Site account

- A link you asked for says how it ended on whatever page you are, and the account card is first in
  Settings.

### Alarms

- The beep for a game that is not being read comes with a notice that says why.

## 2.0.0-alpha.3 (2026-12-21)

### Character

- A live map of what is around your character: players, party members, enemies, private stores,
  mobs, NPCs and items on the ground, with the blows and skills of the last seconds.
- Beside it, the players in view with their class, level and gear.

### Sessions

- The session list stays put while a session runs, with a small stop button beside the clock.
- The popup of a timeline segment says how many shots the stretch used.
- The party block shows each member's last seen gear.
- Adena and quest items are counted more accurately around quest hand-ins and party members joining
  a fight.

### Market and wealth

- A trader who left disappears from the Data collection map and the market's item lists.
- Prices follow one set of rules with the site, loaded from the server. No-grade equipment is held to
  its shop's price, so a single absurd ask no longer inflates your wealth.

### Items

- The New Year event's items and NPCs have names and icons; a time-limited item shows when it ends.
- Gear tooltips no longer say that jewellery and armour enchantment are not shown.

### Site account

- A linked application also sends daily counts of its use: how often and how long each page is
  open and how often each alarm rings. Only numbers, no names, text or game data; nothing is sent
  without a link.

## 2.0.0-alpha.2 (2026-12-15)

### Site account

- Link the application to your account on l2reborn.tools: a "Link" button in the status strip and a
  site account card on the Settings page. The status strip shows whether you are linked and whether
  the server can be reached.
- Once linked, the application sends the summaries of your sessions, PvP fights and wealth, so you
  and your group can see them in the site's cabinet. Deleting a session here removes it from
  the site too.
- Only a linked installation uploads to the server.

### Updates and feedback

- The application checks for updates, shows what changed since your version, and installs the new
  version when you ask. Updates are signed.
- Settings has "Found a bug", "Suggest an idea" and "Telegram chat" links.

### Market

- The items are on two tabs, Selling and Buying.
- The trade log shows the opening and the result of your own store: offered against traded, online
  and offline.

### Wealth

- An item traded on one side only is valued at that side's best price, and a market price is kept
  between the best sell and the best buy price.
- The item list fills the window with a single scroll bar.

### Summary, PvP and pages

- Summary: last month, EXP as a share of levels, and a PvE / PvP switch.
- PvP: clans and alliances of the participants, and the fight list names the five opponents who did
  the most damage. The PvP, trade log and chat pages follow the character chosen in the navigation.
- The status strip blinks the game's badge while reading begins and links l2reborn.tools.
- Quest items handed in no longer count as loot of the session.
- The Settings cards stretch to the window's width.

## 2.0.0-alpha.1 (2026-12-12)

The first public test release.
