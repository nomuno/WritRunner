# WritRunner

Cheapest-path Craftsman's Writ reputation planner for WoW: Forever, using Auctionator prices, with a run tracker, map pins, and bag check.

**Version 1.4.1** · Interface 16001 · WoW: Forever · by Darth

## Install with WowUp

1. In WowUp, pick your WoW: Forever installation.
2. Go to **Get Addons** → **Install from URL**.
3. Paste `https://github.com/nomuno/WritRunner` and install. WowUp checks this repo's releases for updates.

## Manual install

Download `WritRunner-1.4.1-forever.zip` from the [latest release](https://github.com/nomuno/WritRunner/releases/latest) and unzip it into `World of Warcraft/_forever_/Interface/AddOns`.

## What's new in 1.4.1

Saved data stays compatible: an active run (and its progress), the locked plan, completed writs, the purchase log and logged Coin Pouch stats all survive a plain /reload.

- **31 more Artisan turn-ins mapped.** From the Wowhead Forever quest pages (end NPC) and NPC map data, checked 12 Dec 2026. 44 of 45 Artisan writs now have an NPC, zone and coordinates. This includes Sniper Scope (Suspicious Adventurer, Western Plaguelands 65.4, 76), Distilled Firewater (Bor'dorc, Winterspring 64.8, 33.2), Ebon Shiv (Xizzer Fizzbolt, Winterspring 60.8, 38.4), Imperial Plate Chest (Injured Soldier, Eastern Plaguelands 62.8, 43.2), Huge Thorium Battleaxe (Cenarion Hold Berserker, Silithus 56.4, 36.4) and Field Repair Bot 74A (Kaylaena Springwhisper, Mount Hyjal 60.2, 61.4). Only **Tranquil Mechanical Yeti** is still unconfirmed. These turn-ins are tagged **wowhead**, and they count as confirmed, so Hide unconfirmed no longer hides them. Rayan Dawnrisen, Joy Ar'nareth and Archmage Xylem carry a note in the tooltip and tracker: Sanath Lim-yo at about 28, 50 teleports you up the tower. writs.json now matches Data.lua (rep 175/225/300, levels 1/20/35).
- **Coin Pouch item 284586 is the Artisan pouch.**
- **Estimated net uses fixed post-Dec-8 Coin Pouch baselines.** Writs are one-time now, so averages can no longer be learned run after run. Each tier uses Blizzard's Dec 8 cap x 88.1%. That 88.1% is the share of the cap your 13 post-hotfix pouches paid on Dec 12 (29g 51s 19c of a possible 33g 50s). The results are Journeyman **88s 10c** (cap 1g), Expert **2g 20s 24c** (cap 2g 50s) and Artisan **5g 28s 57c** (cap 6g). The old pre-hotfix Artisan seed (74.56s) is retired. Opened pouches are still logged (/writs pouches), and run totals still use the gold you actually loot. A locked plan now recomputes pouch and net from the current baseline (only the cost stays frozen). The #3 estimates refresh when a pouch is opened or /writs pouches reset is run.
- **History moved to the main window.** It is now a History button in the header, beside the close X, and the tracker no longer has one. The History window scrolls (with a scroll bar and the mouse wheel). It shows the current run, saved runs (the last 50, up from 10), and **every writ this character turned in**: when, tier, profession, rep, planned cost, quest gold and turn-in NPC. Each turn-in is recorded once, whether it comes from a run step, Skip / Mark done (shown as "marked done") or a writ turned in outside a run.
- **History starts at the Dec 8 hotfix.** On the first load of 1.4.1, a one-time migration (historyVersion 2) runs for any older install. It removes run history from before 2026-12-08 00:00 MST, plus entries with no timestamp. It keeps everything from Dec 8 on, and adds the writs already done in an active run. Completed marks, the active run, the plan lock, the buy log and logged pouch stats are not touched.
- **Show/Hide tracker button.** The main window button says **Show tracker** whenever the tracker is not on screen. It updates right away when the tracker is toggled, closed with its X, opened by Start run, or closed by End run.

---

This repository is published automatically from RobForge (Darth's self-hosted addon site). Changes made directly on GitHub are overwritten by the next publish.
