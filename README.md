# Retainer Seller

Sell through all your retainers from one window. It opens by itself at a summoning bell, or anywhere with `/rseller`.

Nothing is sold, listed or taken down until you press **START**. Things that begin right away when you click them: gil, entrusting, buying back and sorting.

## Install

You need FFXIV started through XIVLauncher, with Dalamud (plugins) switched on.

1. In the game, type `/xlsettings` and open the "Experimental" tab.
2. Under "Custom Plugin Repositories", paste this address into the empty line, press **+** and save:
   ```
   https://raw.githubusercontent.com/KyokoKamiya/RetainerTool/main/repo.json
   ```
3. Type `/xlplugins`, search for **Retainer Seller** and install it.

**Updates** show up in `/xlplugins`. To have them installed by themselves, turn on auto-updates in Dalamud's settings, for plugins from custom repositories too.

**Before you use it**
- It clicks through the retainer windows for you and checks prices by itself at the bell. Third-party tools are against the game's rules, so you use it at your own risk.
- It's still new. Start with one or two cheap items and look over the list before you press START.
- After a big game patch it may stop working until there is a new version.

## Home

At the bell you first see what sold since you last opened it, how much gil that made, and your total. The sales come from the game's sale history, which only remembers the last 20 per retainer. The tab "0 Home" brings it back.

The big part on the left shows how things stand and what's worth doing now. A turning circle means something is still being looked up:
- **Things your retainers store already:** one button moves them there.
- **More than 5,000 of a crystal:** one button gives your retainers the surplus. You keep 5,000 of each.
- **Free sale places:** the items that would probably earn the most within a week, going by price and how many are sold per day. The plus picks one, the crossed-out eye never suggests that item again. The list is longer than your free places, so you can choose. Crystals are only suggested if you and all your retainers have 8,000 or more of one kind, and then 5,000 of it. The button below picks the best ones, as many as fit, and goes to the prices.

## Sell something in 3 steps

1. **Inventories.** Your inventory is at the top, below it the bags of each retainer, all on one page. Click what you want to sell, then press the green button.
2. **Set prices.** Every item starts 1 gil below the cheapest listing. Click another listing, click a past sale to use its price, or type your own. At the top you see what everything brings if it sells. "Take off sale" ends all listings of an item instead, "Leave out" changes nothing about it.
3. **Check and start.** Look over the list and press **START**.

**EXIT** at the top right leaves the bell. If something is still being done, it asks first.

## What it does by itself

As soon as the bell is open, one after the other:

1. It reads your retainers, if the last time is more than 10 minutes ago.
2. It looks up the prices of what's in your inventory, the most valuable things first.
3. It does the same for what your retainers store.

   Prices in your inventory are looked up at most every 10 minutes, those of stored items every 30.

4. It looks for listings of yours that are undercut and picks them for a new price. If you take that mark away, it stays away.

It never sells anything or changes a price by itself. There's only one thing it moves: if you've marked something for sale that lies with a retainer whose 20 sale places are taken, it brings it to your inventory once you're at "Set prices", so that another retainer can look up its price and sell it. That needs a free slot in your inventory.

**Whatever you click comes first:** the plugin finishes the item it's looking at, does what you asked, then goes on. Several things wait in line: the button "waiting" next to the progress bar shows them, and there you can take one out.

If the sale places of all retainers are taken, the game can't show prices for new items. Then go by the Universalis prices, or type one.

## Marking items

| Click | In the bags | On the tab "Currently on sale" |
|---|---|---|
| Left click | Market board (blue) | New price |
| Right click | Vendor (orange) | Off sale |
| Ctrl + click or drag | Moves it, see below | - |
| Same click again | Removes the mark | Removes the mark |

**Moving things**
- **Ctrl + click** asks who should get the item.
- **Ctrl + drag** lets you drop it on any slot: in your inventory, at a retainer, or from one retainer to the other. If something else lies there, it makes room. In the same bag the two swap places.
- **Ctrl + right click** picks several. Then Ctrl + click or Ctrl + drag one of them to move them all.

It happens right away in the background, or waits in line if something else is being done. Until then the item has an hourglass.

Drag a rectangle to mark many at once. Your marks are saved all the time, also when the game or the plugin restarts.

Crystals have their own row below each inventory. They are sold in listings of 5,000: with 9,000, one listing goes up and 4,000 stay with you. In step 2 you can change that.

**Signs on the items**

| Sign | Meaning |
|---|---|
| Coloured edge | What one of them sells for. The colours are explained below the grid |
| Turquoise box | A retainer already has some in their bags |
| Green tick / amber shirt | Gear that is / isn't in your glamour dresser or armoire |
| Red lock | In a slot you locked. "All shown" leaves it out |
| Shield | Part of a gear set, can't be marked for selling |
| Chain / hammer | Bound to you / needs repair, so the market board doesn't take it |

## Prices

- **"bait?"** marks a listing far below the others and below past sales. It's only a hint, you decide.
- **Percentages** compare with your current price. For something not on sale yet, they compare with what it usually sells for.
- **Your own listing** isn't undercut: you get the same price.
- A price check counts for 10 minutes.

**Good to know**
- More of something you already sell is joined with that listing. You can switch that off per item in Prices.
- Each retainer has 20 sale places. The plugin spreads your items over all of them. If there isn't enough room in total, it suggests what brings the least.

## Buttons at the top

- **Gil:** what all retainers have together. Type how much you want, it's taken from whoever has it. "Put away" gives it to whoever has room.
- **Currently on sale** (big tab next to the steps): everything your retainers sell, with your price, the cheapest one, and whether you're undercut. Left click gives a listing a new price, right click takes it off sale. "Check for undercuts" picks every undercut listing for a new price. What was checked in the last 5 minutes isn't looked up again. "Clear" takes all of that back. "On sale for" shows how long something has been waiting for a buyer, also over new prices: amber from 7 days, red from 14. Click the column to see the oldest first. A plus means it may be longer, because it was on sale before the plugin first saw it.
- **Entrust duplicates:** gives retainers more of what they already store. Untick what you want to keep, it's remembered. Locked and marked items always stay.
- **Sort bags:** see below.
- **Earnings:** gil per day, best items and latest sales.
- **What was done:** everything the plugin did, and what was skipped and why.
- **On sale twice:** shown if the same item is listed more than once. "Unite" turns it into as few listings as possible.
- **Ventures and gear:** opens a retainer's own menu in the game. Press "I'm done" afterwards.

**Sold something to the vendor by mistake?** It's listed at the top with a "Buy back" button until that retainer leaves. Buying back costs 10% more than you got. Before the retainer leaves, the plugin asks you.

## Sorting bags

1. Choose a bag at the top left. The saddlebag has to be open in the game. For a retainer there's a button that opens their bags.
2. Left click selects slots, right click locks them. Drag for many. If you select nothing, all unlocked slots are sorted.
3. Put the rules on the right in the order you want.
4. Press **Sort**. "Undo" brings the old order back, but merged stacks stay merged.

"Inverted" fills the bag from the last slot, so the free slots are at the beginning. The game's own sort button knows nothing about your locks.

## If something goes wrong

- **It stopped:** the reason is shown at the top. It stops when something isn't as expected and never repeats a sale. "Continue" goes on with whatever is left.
- **Something was skipped:** "What was done" lists what and why.
- **It waits:** if you have one of the game's retainer windows open, the automatic work waits until you close it.
- **Prices are refused:** the game only allows a few checks in a row. The plugin waits and tries again by itself.
- **Gear shows "not stored", but it's in the armoire:** open the armoire once.
- **Avoid clicking in the game's retainer windows** while it's working.

## Settings

The cog in the title bar: what it does by itself at the bell, colours, value limits, and which signs are shown.

## Privacy

Prices come from Universalis, the same source Price Insight uses. Only item numbers and your world are sent. Everything else stays on your PC.

