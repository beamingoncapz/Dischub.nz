---
layout: guide
title: "Coins and items"
order: 2
summary: "Earn your first coins and decide what to do with them."
permalink: /economy.html
---

## Get your first payout

1. Run `/daily` to collect your reward. Come back on consecutive days to build a streak.
2. Open `/balance` to see your wallet and bank. Use `/history` for a private list of recent transactions.
3. Try `/work` for another payout. **Quick Shift** gives base pay, or you can pack orders for a bonus.

## Save or spend

To deposit 100 coins, run `/bank`, choose **deposit**, and enter **100** as the amount. Leaving the amount blank moves your entire wallet. Wallets can be robbed, and crews can target banks with a heist.

Run `/shop` to browse your server's items. Read the description, check the price, and choose **Buy**. Open `/inventory` afterwards. Some items work while you carry them, and others have a **Use** button.

## Command and item details

<details markdown="1">
<summary>Wallet, bank, and transfers</summary>

| Command | What it does |
| --- | --- |
| **`/balance`** | Your wallet and bank balances. Only you can see your own; a staff member can check someone else's. Every amount is written out in full — `3,847`, `12,000,000` — so the figure you read is the figure you hold. |
| **`/history`** | Review your recent economy transactions and page back through them. The reply is private to you. |
| **`/richest`** | The server's bank balances, ranked. Wallets are not shown; use `/balance` for your own. |
| **`/daily`** | Claim the daily reward. Claiming on consecutive days builds a streak, and a **Streak freeze** from the shop covers days you miss — **activate** one from `/inventory` and it protects your streak for a run of days, so claim late and it carries on instead of resetting. |
| **`/work`** | Pack and seal two orders for bonus pay, or take the base payout with **Quick Shift**. |
| **`/bank action: amount:`** | Move coins between your wallet and the bank. Banked coins may earn interest if the server has enabled it. Leave the amount out and the whole balance moves — your entire wallet on a deposit, your entire bank on a withdrawal, interest included. `/withdraw` (or `/wd`) is the same command with the direction already chosen. |
| **`/pay user: amount:`** | Send coins to another member. Add `into:bank` to put them straight into their bank instead of their wallet. An amount can be written in shorthand — `1.5k`, `2M` — and that works everywhere the bot asks for one. |

**History** keeps your last 20 economy movements: daily and work rewards, bank moves and interest, payments, gamble results, robs and the fines they can cost, heist outcomes, **bank raids** — the crew's payout and, for the member who was aimed at, what left their bank — blackjack hands, and shop purchases. Each entry shows the amount, what caused it, your wallet afterwards, and when it happened. Older entries drop off as new ones arrive.

</details>

<details markdown="1">
<summary>Robberies and crew heists</summary>

| Command | What it does |
| --- | --- |
| **`/rob user:`** | Try to rob someone. Whether you succeed, how much is taken, and how long you must wait afterwards, are server settings. A failed attempt costs you the configured fine, paid from your **wallet first and then your bank** — so keeping your coins banked does not make robbing free — and if you cannot cover it you are told that plainly and lose everything you had, which is the most the fine can take. A padlock from the shop makes attempts against you less likely to land, bolt cutters or a lockpick get you past one, and a mine can end the attempt badly for the robber — see **Items that work while they are held** below. |
| **`/heist [user]`** | Start a crew heist others can join from the post. Add `user:` to aim it at that member's **bank** instead of the house. |

**Heists** need a crew of at least four members who can each cover the stake, and the host has sixty seconds to launch once the crew is assembled. A bigger crew improves the odds up to a point, every member stakes the same amount, and the launch re-checks that each of them can still afford it — so spending your coins while the crew is waiting will drop you from the run. A failed heist forfeits the stake. Press **Join crew** to join and **Leave crew** to drop out again — leaving costs you nothing, because nothing is staked until the host launches. If the **host** leaves, the whole call closes: nobody else can launch it, and no coins were ever at risk.

**A heist aimed at a member** — `/heist user:` — is the one thing that takes from a **bank**. The crew, the stake, and the odds are the same as any other heist; what a win pays out of is the target's bank rather than the house, so a well-banked member is worth aiming at and a thin one is refused outright. The share of the bank and the cap on it are server settings: the crew is shown the bank's size and what they would each clear before anybody joins. A failed raid takes nothing from the target and costs the crew their stake, and a target who empties their bank during the sixty seconds calls the whole thing off. Whatever happens, the member you aimed at is told.

</details>

<details markdown="1">
<summary>Shop</summary>

- **`/shop`** — what's for sale, optionally filtered with `category:`. Items appear in the order the server's staff arranged them.
- **`/buy item: quantity:`** — buy an item, up to 100 at a time. The `/shop` panel's **Buy** button does the same thing by asking: for an item sold in quantities it opens a short form with the number in it, already filled in as 1, so you can press **Submit** for one or type a number for more, and anything that is not a whole number from 1 to 100 is refused without spending anything. Items that are only sold one at a time — a payout like coins, or a mention reaction — skip the form and buy straight away, because there is nothing to choose.
- **`/sell item: quantity:`** — sell items you are holding back to the shop for a share of their price, which is a server setting (half by default, and **0 means selling is switched off**). It sells only what you actually hold, asking for more than that sells what you have, and an item the shop has retired can still be sold. **If an item was working while you held it, selling it ends that** — the receipt says so, because it is the one thing a sale can cost you.
- **`/inventory`** — your items. Add `user:` to see someone else's. The panel's **Use** button works for items that can be used from there, and its **Active effects** button shows **your own** running perks — never the other member's, whatever the panel is pointed at. An item that works while you hold it says so on its own line and has no **Use** button, because there is nothing to spend.
- **`/gift item: user: quantity:`** — give an item from your inventory to someone else. You can only give what you actually hold, and the bot tells them it arrived.
- **`/trade user: offer: request:`** — offer one of your items for one of theirs. Both options autocomplete to what the two of you actually have, the offer is posted so they can see it, and they have five minutes to accept or decline. Nothing is taken from you until they accept, and you can withdraw the offer with the **Withdraw** button.
- **`/use item: user:`** — use an item, targeting another member when the item allows it.
- **`/effects`** — active effects on you, or on another member with `user:` if you are staff. The **Active effects** button in `/inventory` is the same list for yourself, without leaving the panel. Identical perks are **collapsed**: twelve locks of the same strength are one line reading `· ×12` rather than twelve rows of the same sentence, and a long list ends with `…and N more active effect(s).`

Items can hand out roles, coins, XP, levels, nicknames, boosts, bundles, mystery rewards, warning clears, jail tokens, bail cards, or Teller Docs, depending on what the server has set up. Some apply the moment you buy them, some wait in your inventory until you use them, and some **work for as long as you hold them** — an item like that is doing its job while it sits in your inventory, and handing it to someone else takes the effect with it. A **padlock** and a set of **bolt cutters** work that way by default, so a lock you are carrying is already protecting you, and a **landmine** is armed the same way while it sits in your inventory. Handing an item like that to someone else — or selling it back to the shop with `/sell` — takes the effect with it. **Bait** is bought from the shop like any other item, and it fills your bait box the moment you buy it: the box decides how much fits, and a purchase too big for it is refused rather than half-used. Read an item's description before you spend on it.

A **padlock** protects you while it is in your inventory — you buy it and it is already working, with nothing to switch on — and makes robberies against you less likely to succeed for as long as you hold it. **Bolt cutters** are the counter, and they work the same way: while you are carrying them, your robbery ignores the target's padlock entirely. A server can set either one to be fitted as you buy it instead, or to wait until you use it — the item's description says which. A fitted lock uses up one of its charges each time it actually turns an attempt away, so an attempt that was going to fail anyway costs you nothing. Carrying more than one lock is no waste either: **the strongest one is the lock protecting you and the one that spends its charge**, so a good lock is never quietly used up behind a weaker one.

A **lockpick** is bolt cutters with a chance instead of a guarantee: at 40 percent it gets through four locks in ten, and it is spent either way — a pick that snaps in a lock is gone. It is the cheaper item for exactly that reason, and nothing else about it changes: a pick that fails leaves the padlock resisting as it normally would.

A **mine** is the item for being left alone rather than for being harder to rob. It does not reduce the odds of anything: a robber who gets past your protection has a chance of setting it off — 50 percent by default, and the server sets it — and a robber who sets one off **dies**. **If you carry a padlock as well, the padlock is what a robber meets first**: a robber your lock turns away never reaches the mine, and only a robber who cuts the lock or beats its odds rolls the mine's chance. That is the whole point of carrying both — the lock is what you rely on, and the mine is what happens to whoever gets past it. When either one does something you are told **which protection it was and how strong it was** — *your padlock (90% protection) turned the attempt away*, *their landmine (50% chance to go off)* — and the robber is told the same thing from their side. Dying empties their whole wallet, and a share of it goes to the mine's owner when that is somebody else; what is left is destroyed, their fitted perks are gone, and what they were carrying is destroyed too — your server decides whether that is **a number of items** (three items is three items, whatever your bag holds, and they come out of your biggest stacks first so you never lose your only one of something while you still have a spare) or a **share of each stack**. Either way the message tells you **which items went**, by name, rather than only how many. A mine goes off instead of the robbery: nothing is stolen and no fine is paid, so a mine is not a robbery that failed — it is a different thing that happened to the member who tried. A mine with a charge count is spent one explosion at a time, so an unlimited mine is a permanent deterrent and a single-use one is a nasty surprise. When it goes off you are told about it, and told **who set it off** — the server decides whether that reaches you by DM or in a channel.

A **lifesaver** is the one item that cancels a death, and it is the only reason to carry something purely on the chance of dying. While it is in your inventory, the next death that would have been yours — a landmine blast, or anything else that can kill a member later — is taken by the item instead: your wallet, your items, and your perks are all left alone, and the lifesaver is spent doing it. It has nothing to switch on and nothing to configure.

**A Streak freeze** is spent by **activating** it, not by the day it saves: go to `/inventory` (or run `/use` on it) and it buys you a run of days — three by default, and the server sets it — during which a day you miss at `/daily` does not reset the streak. Activating it consumes the item, and the protection runs from that moment and ends by itself; activating a second one adds its days onto the end of the first rather than starting over. `/effects` (and **Active effects** in the inventory) shows the protection with the time it ends, and `/history` records the day it saved. A day you claim on time costs you nothing, and if the server has the streak rule turned off nothing happens at all.

Being robbed is always about the **wallet**: nothing reaches into your bank, so coins you have deposited are safe from a robbery. One thing does reach a bank, and it is not a robbery: a **heist aimed at you** (`/heist user:`) takes from your bank rather than from the house, which is what makes banking worth doing and raiding worth trying. It is a crew action — at least four members, each covering the stake — and it tells you either way, whether it landed or not. The shop, and the items above, are the other half of that game — and `/effects` (or the **Active effects** button in `/inventory`) lists what is running on you, which is how you check that the padlock you bought is really protecting you. Note that a padlock, a landmine, cutters, a pick, and a lifesaver are all about `/rob`: a raid is aimed at a bank rather than a wallet, so none of them changes it.

**Teller Docs** are spent for a private look at what everyone is really worth: the reply ranks every member by their wallet and bank together, ten to a page, and only you can see it. `/richest` is the public version, and it shows bank balances alone.

</details>

<details markdown="1">
<summary>Jail and bail</summary>

Available when the server runs the jail features:

- **`/jail`** — your sentence and how much of it is left. Add `user:` to check another member.
- **`/bail`** — pay the configured bail to release yourself, or another member with `user:`, if you meet the server's requirements.
- **`/use item: user: reason:`** — spend an item from your inventory, targeting another member when the item allows it. A jail token is spent the same way; if you own exactly one you can leave `item:` off and it is chosen for you.

Sentences, immunity, token effects, and the bail cost are server settings. The bot tells you when a sentence starts and ends, by DM or in a channel, depending on how the server has set its notices.

</details>
