# PoE 2 Hub: desktop app

A free Windows app for **Path of Exile 2**, earlier called PoE2 Planner. Press a hotkey over an item and see what to list it for, without leaving the game. It also prices Ritual and Expedition rewards, helps with Currency Exchange orders, values your stash, also the Currency, Essence and league tabs, times your maps and guides you through the campaign.

### [⬇ Download the latest version](https://github.com/liszkag/poe2planner-releases/releases/latest)

| File | Pick it when |
|---|---|
| `PoE2-Hub-Setup-….exe` | You want the normal install. It updates itself. |
| `PoE2-Hub-Portable-….exe` | You don't want to install anything. You download new versions yourself. |

**Every new version is scanned with VirusTotal.** Each file has its own link to the scan results, next to its SHA-256, under "Check the files" on the [release page](https://github.com/liszkag/poe2planner-releases/releases/latest).

The planning tools also work in the browser, with nothing to install: **[poe2hub.com](https://www.poe2hub.com)**

## Quick start

1. Install and start the app. It sits in the tray, next to the clock.
2. Set the game to **Windowed Fullscreen**.
3. In game, point at an item and press **Ctrl+Q**.

## Features

1. [Price check](#1-price-check-ctrlq)
2. [Ritual and Expedition reward prices](#2-ritual-and-expedition-reward-prices-altr)
3. [Currency Exchange help](#3-currency-exchange-help-altr)
4. [Stash value and special stash tabs](#4-stash-value-and-special-stash-tabs-altr)
5. [Item info and dangerous waystones](#5-item-info-and-dangerous-waystones-altd)
6. [Map timer and session history](#6-map-timer-and-session-history)
7. [Campaign checklist](#7-campaign-checklist-altg)
8. [What sells](#8-what-sells)
9. [The full planner](#9-the-full-planner-shiftspace)
10. [Small helpers](#10-small-helpers)

### 1. Price check (`Ctrl+Q`)

<img src="images/price-check.png" width="440" alt="Price check card for a rare ring: List at 6 c, what similar ones ask, and the listings found">

Point at an item and get **one price to list it at**. The app picks the modifiers that matter, searches the trade site and shows the similar listings behind the price.

- Works for rares, uniques, currency, gems, waystones, tablets and more.
- Tells you how sure it is. "Rough guide" means prices of such items vary a lot.
- The card doesn't take the mouse or the keyboard from the game: point at the next item and press the key again, or move the pointer onto the card to use it.
- **F** opens the filters if you want to choose the modifiers yourself, **R** checks again, and **Trade** opens the search on the trade site.
- **Alt+Q** shows only the market price, in a small card and with no trade search.
- **Alt+E** copies a price note for the item, ready to paste when you list it.

Prices come from what sellers *ask*. Nobody outside the game can see what items really sold for.

### 2. Ritual and Expedition reward prices (`Alt+R`)

Open the reward window and press the key. Each reward the app recognises gets its price, and the best one is marked.

**Ritual:** every offer in the Favours window, with a list beside it.

<img src="images/ritual.jpg" width="720" alt="Ritual Favours window with a price on each offer and a list of offer prices beside it">

**Expedition:** every Runeshape Combination, with advice on which to pick based on the runes you want.

<img src="images/expedition.jpg" width="720" alt="Expedition Runeshape Combinations with prices and the Chain advice card">

This needs Windowed Fullscreen and the game in English.

### 3. Currency Exchange help (`Alt+R`)

<img src="images/exchange.jpg" width="720" alt="Currency Exchange window with the Exchange order card beside it, showing the amounts to type">

The same key at the Currency Exchange tells you **which numbers to type**. Hover Market Ratio and hold **Alt** while you press it: the app then reads the other sellers' orders too, so you can choose between a quick trade and a better price.

### 4. Stash value and special stash tabs (`Alt+R`)

<img src="images/stash-value.png" width="820" alt="Stash value table with asking price, market price and suggested price for each item">

See what everything you have listed for sale is worth, and which prices need a change.

- Compares your price with the market and marks items that are priced far below it, above the usual range, or unsold for days.
- Suggests a new price and copies the note for it.
- Finds the item in your stash for you.
- Tracks your profit while you play.

It sees only **public and Merchant tabs**, because that is all the trade site shows. You can add other items by hand.

**Special tabs:** open one in game and press **Alt+R**. Each tile gets the market price of one item, and a card lists what every stack is worth and the tab's total. Works for the Currency, Essences, Augments, Ritual, Breach, Fragments, Abyss, Expedition and Delirium tabs, without making them public.

<img src="images/stash-tab.jpg" width="720" alt="Ritual stash tab with a price on each omen and a card with the worth of every stack and the tab's total">

### 5. Item info and dangerous waystones (`Alt+D`)

<img src="images/item-info.png" width="400" alt="Item info card for a rare ring with tiers, roll bars and open modifier slots"> <img src="images/waystone.png" width="400" alt="Item info card for a waystone with the modifier to avoid marked in red">

- **Gear:** each modifier's tier and how good its roll is, room for more modifiers, crafting advice, and a comparison with the gear in your planned build.
- **Waystones:** the modifiers to avoid are marked in red before you open the map. You choose which ones count as deadly.

### 6. Map timer and session history

<img src="images/hud-map.png" width="420" alt="Line over the game: map name and tier, time against average and best, deadly modifiers">

A small line over the game shows your time in the map against your average and best, plus the deadly modifiers of a waystone you checked first. Hold **Alt+H** to hide it.

<img src="images/session-maps.png" width="820" alt="Session and maps view with maps per hour, deaths and the map history">

The **Session & maps** view keeps the history: maps per hour, deaths, time by map and tier, and an estimated profit per map when Stash value scans run while you play.

### 7. Campaign checklist (`Alt+G`)

<img src="images/hud-campaign.png" width="440" alt="Line over the game: the campaign step to do now and the next one">

What to do now, what comes next and how to get there, for all six acts, shown over the game. **Most steps tick themselves** as you play. **Alt+V** ticks a step and **Alt+C** takes it back; you can also set a key that skips a step.

<img src="images/campaign.png" width="820" alt="Campaign checklist with the steps of act 1 and the permanent rewards">

It also keeps track of permanent rewards (passive points, resistances, Spirit), so you don't miss any, and shows your own notes for each zone.

### 8. What sells

Scans the trade site to show which modifiers make an item expensive: rares, crafting bases, jewels, breach amulets, uniques, tablets and Sanctum relics. Jewels, uniques, tablets, relics and breach amulets show market data right away, without a scan of your own. Use it to decide what to pick up and what to craft.

### 9. The full planner (`Shift+Space`)

<img src="images/planner.png" width="820" alt="PoE 2 Hub home page with currency rates, build import and all tools">

Everything from [poe2hub.com](https://www.poe2hub.com), one key away from the game:

- **Builds:** passive tree, skills, equipment and calculated stats, with Path of Building import. Save as many builds as you like, switch between them, back them up to a file, and share one with a short link.
- **Inventory:** your saved items and the items of builds you imported or opened, in stash tabs like in the game. Paste an item you copied in game, or make your own, and see what it changes in your build.
- **Timeless jewels:** enter the number on a Heroic Tragedy or Undying Hate to see every notable it gives and what it does to your DPS and EHP. **Best numbers** lists the ones that do the most for your build, each with a trade search. On the game's passive tree you can also point at a notable inside the jewel's ring and press **Alt+R**: the app reads its new name for you.
- **Crafting:** a bench to try crafts with estimated chances and cost before you spend currency.
- **Search text:** a regex builder for your stash, vendors, waystones and tablets.
- **Endgame:** atlas tree, Atlas Masters, Genesis tree and more.
- **Reference:** uniques, base types, modifiers, essences, omens and currency, with market prices where there are any.

### 10. Small helpers

- **Saved searches in game:** **Alt+F** types a saved regex into the stash or vendor search. **Alt+T** opens a saved trade search in your browser.
- **Notifications** for whispers and players joining your hideout while you are in another window, for deaths in maps, and for new patch notes.
- **Ctrl + mouse wheel** over the open stash switches tabs.
- **F5** takes you to your hideout. You can also set keys for `/exit` and for up to five chat commands of your own, such as `/remaining`.

## Default hotkeys

Change or turn off any of them in Settings → Hotkeys. Side mouse buttons work too.

| Key | What it does |
|---|---|
| `Ctrl+Q` | Price check |
| `Alt+Q` | Quick market price |
| `Alt+D` | Item info |
| `Alt+R` | Ritual, Expedition, Currency Exchange and special stash tabs; a Timeless jewel's notable on the passive tree |
| `Alt+E` | Copy a price note for the item |
| `Alt+W` | Open the item's wiki page, trade search or planner page |
| `Alt+F` | Saved regexes |
| `Alt+T` | Saved trade searches |
| `Alt+G` | Campaign checklist |
| `Alt+V` / `Alt+C` | Campaign: tick the step / undo |
| `Alt+H` (hold) | Hide the line over the game |
| `Shift+Space` | Open the planner |
| `F5` | Go to your hideout |
| `Ctrl+Shift+N` | Start a new session |

## What the app does on your computer

- **Reads** the item you point at (it presses Ctrl+C for you), the game's log file, and screenshots of the game when you press Alt+R at a reward or exchange window, on a special stash tab or over the passive tree. While the prices are shown it looks again after your clicks, key presses and scrolling, to see whether the window closed or changed. Screenshots are read on your PC and are not sent anywhere.
- **Presses keys for you** only in answer to your own key press or click: copying an item, typing a saved search, switching stash tabs, sending `/hideout` or another chat command you set a key for.
- **Searches the trade site** from your computer, within its limits. If you check many items quickly, you may have to wait a moment. The trade site's interface for this is not official, so Grinding Gear Games may change or block it.

## Common problems

- **Windows warns about an unknown publisher:** click *More info*, then *Run anyway*. Download the app only from this page. Each release lists its files' SHA-256 and a link to their VirusTotal scan under "Check the files".
- **Nothing shows over the game:** set the game to Windowed Fullscreen, click into the game, and press the hotkey again.
- **A hotkey does nothing:** another program may be using it. Pick a different one in Settings → Hotkeys.
- **Alt+R doesn't recognise the window:** the game has to be in English.
- **Stash value finds nothing:** set a stash tab to Public or use a Merchant tab, price the items, and wait a few minutes for the trade site to show them.

---

Some screenshots use sample data; prices change all the time.

Not affiliated with or endorsed by Grinding Gear Games. Path of Exile is a trademark of Grinding Gear Games.
