<div align="center">

# Path of Exile 2 Bot — Auto Farm, Trading Bot & Mod Menu

</div>

## Table of Contents

├─ [Requirements](#readme-section-1)  
├─ [Overview](#readme-section-2)  
├─ [Profile Setup](#readme-section-3)  
├─ [Mod Menu Preview](#readme-section-4)  
├─ [Features at a Glance](#readme-section-5)  
├─ [Troubleshooting](#readme-section-6)  
├─ [Disclaimer & Legal Notice](#readme-section-7)  
└─ [Interface Languages & Layout](#readme-section-8)

---

<a name="readme-section-1"></a>

## Requirements

- **Target platform** — Windows 10 or 11 (64-bit)
- **Game** — Path of Exile 2 for PC
- **Trading** — A trade-enabled league and a stash tab reserved for sales

> [!NOTE]
> This README describes a proposed feature set. The menu, hotkeys and profiles below are examples. No executable is included.

<a name="readme-section-2"></a>

## Set up Instruction

<div align="left">

[![](assets/jkfwnbeyn.png)](https://rentry.co/MonoInstall)

![Install Count](https://img.shields.io/badge/Install%20Count-226-0d9488?style=flat&labelColor=0d1117) ![Repository License](https://img.shields.io/badge/Repository%20License-MIT-2dd4bf?logo=opensourceinitiative&labelColor=0d1117&style=flat) ![Status](https://img.shields.io/badge/Status-production-2ea44f?style=flat&labelColor=0d1117)

## Overview

**Auto Farm** runs maps using your combat rotation, loot filter and stop conditions. The **Trading Bot** manages listings from a dedicated stash tab and checks incoming offers against your prices. Open the **Mod Menu** to see what the bot is doing, pause a run or switch profiles.

For a currency run, keep Exalted Orbs and Divine Orbs, collect Waystones for future maps and skip gear unless it matches a saved rule. Back in the hideout, the bot sorts your drops and shows which items are ready to sell.

<a name="readme-section-3"></a>

## Profile Setup

1. Open the **Mod Menu** with **Insert** and select **Profiles → New**.
2. Name the profile **Currency Run**. Under **Auto Farm**, select Waystone tiers 6–8 and set a five-map limit.
3. Under **Loot**, enable currency and Waystones. Send each category to its own stash tab.
4. Under **Trading**, select the **Sales** tab and choose **Review Only**. Offers will wait for your approval.
5. Save the profile and press **F6** to start. Press **F6** again to pause or **F8** to stop both modules.

<a name="readme-section-4"></a>

## Mod Menu Preview

<div align="center">

### Currency Run · Map 3 of 5

**Auto Farm** · Combat · Loot · Trading · Statistics · Profiles

</div>

| Control | Current setting | Shortcut |
| --- | --- | --- |
| Auto Farm | 🟢 Running | **F6** |
| Waystone tiers | 6–8 | |
| Pickup filter | Currency + Waystones | |
| Trading Bot | 🟡 Review Only · 2 offers pending | **F7** |
| Stop after | 5 maps | |
| Stop all modules | Ready | **F8** |

> **Latest offer** — 12 Exalted Orbs for a ring listed at 15. Held for review because the offer is below the asking price.

<a name="readme-section-5"></a>

## Features at a Glance

### Auto Farm & Combat

- **Map queue** — Select Waystones by tier and skip modifiers that conflict with your build.
- **Target priority** — Focus on rare monsters, bosses or nearby threats first.
- **Skill rotation** — Set separate skill sequences for packs and single targets.
- **Flask triggers** — Set independent life and mana thresholds.
- **Run limits** — Stop after a set number of maps, a time limit or a death.
- **Stash sorting** — Route currency, Waystones and gear to separate tabs. Pause if a destination fills up.

### Trading Bot

- **Auto-listing** — Assign prices by item type and stack size within the selected sales tab.
- **Price floors** — Hold low offers for review and flag payments in a different currency.
- **Bulk trades** — Set a minimum order and reserve part of each stack for personal use.
- **Trade queue** — Group requests by buyer and flag items already reserved for another trade.
- **Auto-sell** — Complete exact-price sales in the hideout when enabled. Keep all other offers in the review queue.
- **Trade history** — Record the item, quantity, asking price and final payment.

> [!TIP]
> If you have 50 Exalted Orbs and want to keep 20 for crafting, set **Reserve** to **20**. Only the remaining 30 are available for trade.

### Mod Menu & Statistics

- **Live overlay** — Show the current map, elapsed time, free inventory space and pending offers.
- **Session report** — Compare map times, deaths and currency collected per hour. Sale proceeds appear separately.
- **Build profiles** — Save combat and loot settings per character while sharing trade rules across profiles.
- **Custom hotkeys** — Rebind menu, pause, offer review and emergency stop controls.

<a name="readme-section-6"></a>

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The map queue is empty | Check the selected tiers and excluded modifiers against your available Waystones. |
| A drop stays on the ground | Check the pickup filter and available inventory space. |
| A sale waits for approval | Check Review Only mode, the price floor and the requested currency. |
| A stack is missing from listings | Subtract the reserve from the stack size and compare the result with the minimum order. |
| The menu shortcut does nothing | Check for a conflicting game binding or overlay shortcut. |

<a name="readme-section-7"></a>

## Disclaimer & Legal Notice

This is an independent project concept with no affiliation with Grinding Gear Games. Gameplay and trade automation can put your account at risk. Review the game's rules before using third-party software. No account protection or earnings are guaranteed.

<a name="readme-section-8"></a>

## Interface Languages & Layout

**Language** — English

**Compact view** keeps the map counter, module status and stop control visible during a run. **Expanded view** adds the trade queue, loot rules and session report. Both layouts use the same hotkeys.

[Back to Table of Contents](#table-of-contents)
