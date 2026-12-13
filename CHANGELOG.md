# 1.4.1

Saved data stays compatible: an active run (and its progress), the locked plan, completed writs, the purchase log and logged Coin Pouch stats all survive a plain /reload.

- **31 more Artisan turn-ins mapped.** From the Wowhead Forever quest pages (end NPC) and NPC map data, checked 12 Dec 2026. 44 of 45 Artisan writs now have an NPC, zone and coordinates. This includes Sniper Scope (Suspicious Adventurer, Western Plaguelands 65.4, 76), Distilled Firewater (Bor'dorc, Winterspring 64.8, 33.2), Ebon Shiv (Xizzer Fizzbolt, Winterspring 60.8, 38.4), Imperial Plate Chest (Injured Soldier, Eastern Plaguelands 62.8, 43.2), Huge Thorium Battleaxe (Cenarion Hold Berserker, Silithus 56.4, 36.4) and Field Repair Bot 74A (Kaylaena Springwhisper, Mount Hyjal 60.2, 61.4). Only **Tranquil Mechanical Yeti** is still unconfirmed. These turn-ins are tagged **wowhead**, and they count as confirmed, so Hide unconfirmed no longer hides them. Rayan Dawnrisen, Joy Ar'nareth and Archmage Xylem carry a note in the tooltip and tracker: Sanath Lim-yo at about 28, 50 teleports you up the tower. writs.json now matches Data.lua (rep 175/225/300, levels 1/20/35).
- **Coin Pouch item 284586 is the Artisan pouch.**
- **Estimated net uses fixed post-Dec-8 Coin Pouch baselines.** Writs are one-time now, so averages can no longer be learned run after run. Each tier uses Blizzard's Dec 8 cap x 88.1%. That 88.1% is the share of the cap your 13 post-hotfix pouches paid on Dec 12 (29g 51s 19c of a possible 33g 50s). The results are Journeyman **88s 10c** (cap 1g), Expert **2g 20s 24c** (cap 2g 50s) and Artisan **5g 28s 57c** (cap 6g). The old pre-hotfix Artisan seed (74.56s) is retired. Opened pouches are still logged (/writs pouches), and run totals still use the gold you actually loot. A locked plan now recomputes pouch and net from the current baseline (only the cost stays frozen). The #3 estimates refresh when a pouch is opened or /writs pouches reset is run.
- **History moved to the main window.** It is now a History button in the header, beside the close X, and the tracker no longer has one. The History window scrolls (with a scroll bar and the mouse wheel). It shows the current run, saved runs (the last 50, up from 10), and **every writ this character turned in**: when, tier, profession, rep, planned cost, quest gold and turn-in NPC. Each turn-in is recorded once, whether it comes from a run step, Skip / Mark done (shown as "marked done") or a writ turned in outside a run.
- **History starts at the Dec 8 hotfix.** On the first load of 1.4.1, a one-time migration (historyVersion 2) runs for any older install. It removes run history from before 2026-12-08 00:00 MST, plus entries with no timestamp. It keeps everything from Dec 8 on, and adds the writs already done in an active run. Completed marks, the active run, the plan lock, the buy log and logged pouch stats are not touched.
- **Show/Hide tracker button.** The main window button says **Show tracker** whenever the tracker is not on screen. It updates right away when the tracker is toggled, closed with its X, opened by Start run, or closed by End run.

# 1.4.0

Blizzard's December 8 2026 WoW: Forever hotfixes turned Craftsman's Writs into **one-time quests per character** (no longer dailies), raised their rewards, and added level minimums. WritRunner now matches. Saved data is fully compatible: an active run (and its progress), the locked plan, completed writs, the purchase log and Coin Pouch stats all survive a plain /reload.

- **New reputation values.** Journeyman 175 (was 75), Expert 225 (was 125), Artisan 300 (was 200), including the three Sealed writ entries. Rep/g, ranking and the net estimates use the new numbers right away. (Data.lua and gen_data.py updated together.)
- **No more daily reset.** Completed writs are no longer wiped at the server reset, staging is not cleared, and an active run is no longer ended with "daily reset". Anything the game flags as completed (IsQuestFlaggedCompleted) is still marked turned in automatically and stays hidden. The server-reset cycle now only refreshes the plan lock and the AH purchase log (and waits until no run is active, so a run in progress keeps both).
- **Wording.** "Hide done today" is now **Hide completed**, the "reset in Xh Ym" countdown is gone from the window status line and minimap tooltip, and tooltips/popups say completed instead of "today". **/writs reset** still clears WritRunner's own completed marks (and ends any active run), but writs the game flags as completed come straight back as done.
- **Level requirements.** Expert writs need level 20 and Artisan writs level 35 (Journeyman none). Writs above your level are left out of new plans and rankings (the status line shows how many are hidden), and owned bag writs above your level are skipped with "requires level N". Active runs are not touched. If your level cannot be read yet (early login), everything counts as eligible.
- **/writs pouches reset** wipes the learned Coin Pouch averages (it prints the old export line to chat first). Nothing is wiped automatically: your saved samples stay until you choose to reset. The pouch caps were raised on Dec 8 (Journeyman up to 1g, Expert up to 2g 50s, Artisan up to 6g), so any samples from before the hotfix will pull the averages low. The seeded Artisan default (74.56s) is a pre-hotfix average kept only as a conservative fallback; no new numbers were invented. It will be replaced with real data later.

# 1.3.8

- **Apply limits honors the budget, even when the shopping list is locked.** A 5g budget no longer leaves an old 87-writ (144g+) plan in place. The lock still protects the list from Auctionator price updates while you shop, but a deliberate Apply limits (or Enter in the Budget / Max box) now asks to re-plan with the new limits, then rebuilds and relocks. Re-plan also reads the current boxes first, so the budget you just typed is the one it uses. "Limits applied" reports the plan that actually qualifies, not the frozen list.
- **Less lag during an Auctionator scan.** With the window open and the plan locked, price-database updates only flip the #4 "prices changed" banner. They no longer re-rank every writ or rebuild the 87-stop route on each pulse (that was the hitch). Unlocked refreshes are debounced to 1 second. Bag updates no longer rebuild the run tracker when no run is active.

# 1.3.7

- **Coin Pouch totals accumulate.** Opening several pouches in a row (or after the last turn-in, before End run) now counts every one. Previously, gold often arrived in PLAYER_MONEY before the bag-count drop armed a 3-second window, so only a later pouch was recorded (for example 50s 5c from the last bag, and 73s 46c missed). Money gains and pouch-item IDs are matched one-for-one, in either order, and "Received X Silver" chat is used as a backup. Unopened pouches still in bags at End run are still flagged.
- **Per-tier averages persist across runs** in SavedVariables as `{tier, itemID, count, totalCopper, min, max}`. Each open is attributed to a pouch item ID and writ tier when known (or the recent turn-in). #3 net estimates and the End run summary use the learned average, falling back to the seeded default (Artisan 74.56s) or "?" until there is data. Seeded defaults live in one table in Ledger.lua, easy to update later.
- **/writs pouches** prints learned averages, counts, min/max, and item IDs. **/writs pouches export** prints a copyable `WritRunnerPouchStats={...}` line (and an edit box you can Ctrl+C).

# 1.3.6

- **Rep/g on owned writs.** Writs added from **Use writs in my bags** that cost nothing (you already have the writ and its fill item) no longer show a huge Rep/g number. The old sort sentinel looked like 1000000000.00 reputation per gold. The column is now blank, and the tooltip says "Already owned" instead of that figure. Those writs still sit at the top of the plan. If you still need to buy the fill item, Rep/g is the real ratio from that spend. The Net column and plan totals are unchanged and still use gold actually spent (no aggregate rep/g was being inflated).

# 1.3.5

- **Start run checks bags only.** If any writ or fill item is missing from your bags, the tracker does not start. The popup lists each missing item and where it is: in the bank, in the mailbox (last inbox scan, plus today's purchases not yet collected), or not owned, with a hint to visit the bank or mailbox and Start run again. Buttons are **Check again** and **Close**.
- A checkbox in #5, **Allow starting with missing items** (off by default, saved), restores the old **Start anyway** button.
- **Check bags** uses the same location breakdown. The locked shopping list in #4 shows compact tags such as `have 0 (bank 1, mail 1)` and ticks off only items actually in bags.
- Opening the bank or mailbox prints a one-line chat hint if a plan item is sitting there. Mail is scanned on MAIL_SHOW / MAIL_INBOX_UPDATE only while the mailbox is open (no taint, no secure hooks).

# 1.3.4

- Step-by-step buyer compares out-of-pocket cost to the planned cost for the quantity you actually need (scanned unit × need). It no longer multiplies the scanned price by a listing's stack size. A 22-stack at 53s 50c when you need one (scanned 49s 50c) is 4s more (+8%, red), not "10g 35s 50c lower." Per-unit price is shown as secondary info. Extra items from a stack are labeled (e.g. "extra 21") and are not counted as savings.
- Listing selection picks the combination with the lowest total buyout to cover the need: a single at 55s only beats a 22-stack at 53s 50c if it is cheaper overall, and vice versa.
- "Spent X of planned Y" uses this plan's out-of-pocket totals against scanned unit × plan quantity, not the daily buy log and not a prorated stack unit price. The ledger uses the same basis (a 22-stack bought to fill a need of 1 counts the full buyout).

# 1.3.3

- The Auction House title-bar button now attaches to the classic AuctionFrame (Blizzard_AuctionUI) that WoW: Forever actually shows ("Browse Auctions", Search, bottom Browse/Bids/Auctions tabs). 1.3.2 only looked for AuctionHouseFrame, which is not present, so the button never appeared. It is created on AUCTION_HOUSE_SHOW, on ADDON_LOADED of Blizzard_AuctionUI (and Blizzard_AuctionHouseUI if that loads), and via HookScript OnShow on the frame. Anchored left of AuctionFrameCloseButton in the title bar (or TOPRIGHT of the frame if no close button is found), above the Search button and away from Auctionator's bottom tabs.
- `/writs ahbutton` prints which frame was found, the anchor, and whether the button is shown. `/writs buy` is unchanged and still works when the AH is open.
- AH-open detection (step buyer, #4 Buy button, ledger purchase window, MultiSearch fallback) now treats AuctionFrame and AuctionHouseFrame as open. Closing the AH still stops an in-progress buy via AUCTION_HOUSE_CLOSED.

# 1.3.2

- **Use writs in my bags** (checkbox in #2, next to Apply limits): named writs already in your bags or the bank are added to the plan at no writ cost. If the fill item is also on hand, it is not added to the shopping list; otherwise only that item is. Writs whose turn-in NPC has no known path are skipped, with the reason under #3, and are not added. Owned rows are tagged "owned" or "in bank". The setting is saved. While the box is ticked and the plan is not locked, bag changes rebuild the plan; a locked plan stays frozen until you Re-plan.
- **Buy step by step on the Auction House**: a 28×28 note-icon button sits on the AH title bar, just left of the close button (away from Auctionator's bottom tabs). It is created the first time the AH opens, parented to AuctionHouseFrame, and uses HookScript only. The badge shows how many locked-list items are still short. The button is disabled, with a tooltip, until a plan is locked in #4.
- **Estimated pouch return and net gold** in #3: each writ shows an approximate net (~cost minus expected Coin Pouch and any direct quest gold). Totals appear on the qualify line. A **Rank by net gold** checkbox (left of Show all writs) ranks by reputation per estimated net instead of per cost; off by default so existing plans stay the same. Estimates are marked ~.
- Pouch averages are learned in the ledger when a Coin Pouch's gold can be tied to a turn-in (pouch item id, or the pouch opened right after QUEST_TURNED_IN). Until a tier has a sample, only Artisan is seeded (74.56 silver = 7456 copper, Wowhead Looter average; ConquestCapped/Willo also reported ~75s). Journeyman and Expert are not seeded: published ranges disagree (Wowhead Looter Journeyman 5–19s / Expert avg 36s, comments suggesting higher; ConquestCapped 15–21 Nov 2026 Journeyman 22–45s / Expert 50–90s), and there were no samples in SavedVariables. Those tiers show ? in Net until you open pouches after a turn-in.

# 1.3.1

- The actual price paid for each item is saved (per item, for the day, in SavedVariables, so it survives /reload). Buy step by step always records it. Purchases from the Auctionator list or the default Auction House window are also counted when the gold leaves and the item appears in your bags (commodities usually do). Items that only arrive in the mailbox later are not counted unless you bought them with Buy step by step.
- When the last writ of a run is turned in, a popup reminds you to open every Coin Pouch in your bags. It shows how many are still unopened and updates as you open them, plus gold counted so far. Coin Pouches are items 284583–284586 (same name, different ids by writ group).
- Gold from opening those pouches is added to the run (money gained right after a pouch leaves your bags). Direct quest gold from QUEST_TURNED_IN is also added; Forever writs usually pay 0 here, with the gold in the pouch instead.
- End run shows a summary: actual spend, gold from pouches, quest gold, net gain or loss (green/red), that spend against the planned cost, and reputation if it was tracked. If pouches are still unopened, it warns first so you can open them. The last 10 runs are kept; open them with /writs history or the History button on the tracker. The tracker also shows a live Net figure during the run.

# 1.3.0

- New **Buy step by step** (button in #4, or `/writs buy`). With the Auction House open and the plan locked, a WritRunner popup walks the shopping list one item at a time, writ by writ so each item is followed by the one it pairs with. It shows the icon, quantity still needed (minus bags and anything already bought today), the price scanned when the list was made, and the live price from a fresh AH search for the cheapest listings that cover what you need, with the difference in green (cheaper) or red (dearer).
- **Accept** buys it. Commodities buy the whole amount in one click; if the price rises between the quote and the confirm, the popup shows the new total and waits for another click. Separate listings take one click per listing ("Buy 1 of 3").
- **Reject** (click twice) drops every writ that needs the item, and the item it pairs with, from the locked plan. The route is rebuilt and the Auctionator list updated to match. **Skip** brings the item back after the rest of the list; **Stop** closes the buyer and keeps what you bought.
- Handles items with no listings (Reject, Skip or search again), partial quantities (buys what is listed, the rest stays), not enough gold (Accept disabled with what you need vs have), purchase failures and AH errors (shows the reason and searches again), and shows progress (item X of Y, spent vs planned).
- Purchases are logged per day, so items still in the mailbox count as bought in #4 and in the buyer, across Re-plan and /reload.
- Uses the modern C_AuctionHouse API that WoW: Forever runs (SendSearchQuery, StartCommoditiesPurchase / ConfirmCommoditiesPurchase, PlaceBid). The legacy browse API does not fire on this client.

# 1.2.3

- Fixed the shopping list changing while you shop. Every Auctionator search updates its price database, and WritRunner used to re-pick writs on each update and silently rewrite the Auctionator "WritRunner" list. When prices crept up as you bought the cheapest listings, writs fell out of the budget and their items vanished from the list mid-shop. Now clicking AH shopping list in #4 locks the plan: price updates, limit changes and opening the window no longer change the plan or the Auctionator list.
- New Re-plan button in #4 (with a confirm popup showing which writs would be added or removed and the new cost) unlocks, re-picks with current prices, and replaces the Auctionator list. The lock also clears at the daily reset and with /writs reset.
- #4 shows a "Locked" banner, a notice when prices or limits have changed since the list was made, and ticks items off as they land in your bags ([x] / have N). Turned-in writs drop out of the route; nothing is added.
- Clicking AH shopping list again while locked re-sends the same list (handy if you deleted it in Auctionator).
- Auctionator database updates are coalesced so a burst of AH searches refreshes the window once.
- The Auctionator list has never set a max price on its entries (exact-name searches only), so purchases are not price-capped by WritRunner.

# 1.2.2

- Faction-aware Classic travel: routes use Horde or Alliance flight points, ground runs into zones with no own-faction FP (Horde is no longer told to "Fly to Duskwood"), and zeppelin/boat crossings with realistic times. Ordering is shortest-path (Dijkstra) plus nearest-neighbor and 2-opt on those times, so a southern Eastern Kingdoms run prefers Swamp of Sorrows → run to Duskwood → Stranglethorn, then the Grom'gol zeppelin or Booty Bay boat to Kalimdor.
- `/writs reroute` rebuilds the remaining steps of an active run from your current position without losing progress. A `/reload` also reroutes the remaining steps.

# 1.2.1

- Fixed the run timer not starting on the first writ hand-in. `QUEST_TURNED_IN` was recorded by the daily-completion tracker first, which marked the step done as a "daily" update and skipped the clock. The clock now starts on the first real turn-in (quest event, bag fallback, or a daily mark that came from a turn-in), and also if you click Skip / Mark done after handing in. If a run is already past the first step with the timer still stopped, it starts at the next real turn-in.

# 1.2.0

Planner
- Ranks Craftsman's Writs by reputation per gold using live Auctionator prices.
- Max per writ and Budget gold pick the cheapest qualifying plan; Apply limits updates the lists if you do not press Enter.
- Qualify line under #3 shows how many writs fit the limits and estimated reputation (including whether the run reaches the next standing).
- Net column shows cost after the turn-in gold reward (learned in-game the first time you view or complete a writ).
- Show all writs can list every filtered writ, while #4 and #5 stay on the plan.

Shopping and route
- Section 4 shopping list and section 5 route are built from the current plan.
- AH shopping list creates or updates an Auctionator "WritRunner" list when the plan changes.
- Route is a nearest-neighbor tour with travel hints between zones and continents.
- Waypoint next sets a map waypoint (and TomTom, if loaded).

Run tracker
- Start run snapshots the plan and opens a compact tracker with a click-to-open button for the next writ only.
- Numbered world-map pins for each stop; current step is highlighted.
- Reputation bar in the main window and on the tracker; each turn-in is checked so a missed-rep writ is flagged.
- Minimap button (left-click opens WritRunner, right-click toggles the tracker).
- Run timer and distance start at the first real turn-in, not when you click Start run.
- Upcoming tracker steps whose items are not in your bags are shown in red.

Bag check
- After buying and looting mail, Start run (or Check bags / `/writs check`) counts every remaining plan item in your bags.
- A confirm popup lists any missing items (have/need and which writ) and reminds you that mailbox items do not count. Start anyway or Cancel; Check bags uses OK.
- If everything is present, Start run proceeds immediately.

Plan Confirm and Reset
- Checkboxes in #3 stage removals and do not change #4 or #5 until you click Confirm (a popup lists the writs that will be removed).
- Reset under #3 restores only writs you removed there, not real turn-ins. Turned-in rows are locked.
- The status line next to Reset splits "X turned in, Y removed."

Commands
- `/writs` or `/writrunner` toggles the window. `/writs start`, `/writs check`, `/writs track`, `/writs end`, `/writs minimap`.
- `/writs reset` asks for confirmation, then clears all of today's completed writs (turn-ins and #3 removals) and ends any active run.
- `/writs help` lists these commands.
- The daily list also clears on its own at the server daily reset.

Optional: Auctionator (for prices) and TomTom (for waypoints). Interface 16001 (WoW: Forever).
