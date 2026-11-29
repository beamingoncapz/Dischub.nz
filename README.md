# CosmicBot — Member Guide

CosmicBot is the bot behind this server's levels, economy, role menus, support tickets, giveaways, polls, and suggestions. This guide is for members: it covers what you can use, not how the server is configured.

Nothing here is guaranteed to be switched on. Every feature is enabled per server, so the honest list of what is available where you are is the one `/help` shows you. Option names below are written as `option:` — Discord fills them in as you type.

## Start with /help

Open the bot's Discord profile to see its version in the activity line. Some deployments also show a build ID there.

`/help` lists the commands that are available to you, grouped by the modules this server has turned on. Use `category:` to jump straight to one. A command that belongs to staff either won't be shown to you at all or will politely refuse you when you run it; that is normal, and it means the server hasn't given you that job rather than that anything is broken.

Many commands have a shorter version you can type instead — `/bal` for `/balance`, `/inv` for `/inventory`, `/lb` for `/leaderboard`, `/dep 500` (or `/deposit 500`) for `/bank action:deposit amount:500`, `/wd 500` (or `/withdraw 500`) for `/bank action:withdraw amount:500`, and so on. `/help` lists each command's short forms on its row. A short form is the same command, so it does exactly what the full one does.

## Levels and XP

- **`/rank`** — your progress panel: your level and XP multiplier, how much XP the next level needs, and every milestone the server has set up, ticked as you reach it. Its buttons open the **shop**, the **leaderboard**, and your own level-up notification switches (server and DM). Add `user:` to look someone else up, or `private: true` to keep the result to yourself.
- **`/leaderboard`** — the server's XP leaderboard.

XP comes from eligible message and voice activity, subject to the rates, cooldowns, multipliers, and excluded channels the server has set. Voice XP needs other eligible members in the channel with you: bots, the AFK channel, and muted or deafened members don't count. When you cross a level that has a reward attached, the bot grants it — if a reward role is one the bot isn't allowed to hand out, staff have to sort that out.

## Economy

Only available if the server has switched its economy on.

| Command | What it does |
| --- | --- |
| **`/balance`** | Your wallet and bank balances. Only you can see your own; a staff member can check someone else's. Every amount is written out in full — `3,847`, `12,000,000` — so the figure you read is the figure you hold. |
| **`/history`** | Review your recent economy transactions and page back through them. The reply is private to you. |
| **`/richest`** | The server's bank balances, ranked. Wallets are not shown; use `/balance` for your own. |
| **`/daily`** | Claim the daily reward. Claiming on consecutive days builds a streak, and a **Streak freeze** from the shop covers days you miss — **activate** one from `/inventory` and it protects your streak for a run of days, so claim late and it carries on instead of resetting. |
| **`/work`** | Pack and seal two orders for bonus pay, or take the base payout with **Quick Shift**. |
| **`/bank action: amount:`** | Move coins between your wallet and the bank. Banked coins may earn interest if the server has enabled it. Leave the amount out and the whole balance moves — your entire wallet on a deposit, your entire bank on a withdrawal, interest included. `/withdraw` (or `/wd`) is the same command with the direction already chosen. |
| **`/pay user: amount:`** | Send coins to another member. Add `into:bank` to put them straight into their bank instead of their wallet. An amount can be written in shorthand — `1.5k`, `2M` — and that works everywhere the bot asks for one. |
| **`/gamble amount:`** | Bet coins on a coin flip. |
| **`/rob user:`** | Try to rob someone. Whether you succeed, how much is taken, and how long you must wait afterwards, are server settings. A failed attempt costs you the configured fine, paid from your **wallet first and then your bank** — so keeping your coins banked does not make robbing free — and if you cannot cover it you are told that plainly and lose everything you had, which is the most the fine can take. A padlock from the shop makes attempts against you less likely to land, bolt cutters or a lockpick get you past one, and a mine can end the attempt badly for the robber — see **Items that work while they are held** below. |
| **`/heist [user]`** | Start a crew heist others can join from the post. Add `user:` to aim it at that member's **bank** instead of the house. |
| **`/blackjack [bet] [table]`** | Play a hand against the dealer in the channel. Leave `bet` out to open the table card first, where you choose the table and enter your bet. A refusal about your own coins — a bet your wallet cannot cover — arrives privately rather than in the channel, and no card is posted for it. |
| **`/blackjackparty <bet> [table]`** | Open a multiplayer blackjack table other members can join. Each player brings their own bet, everyone plays in turn against the one dealer, and each hand settles on its own stake. |
| **`/fish`** | Fish from a card posted in the channel, where anyone can watch it. |
| **`/fishing shop`** | Buy bait and mend your rod with coins. |

**Fishing** is off unless the server has turned it on. `/fish` posts one public card and casts from it: a pond appears with three shadows under the water, and what is under them depends on what you are fishing with — **a rod decides it**, because the server builds each rod with its own chance of a shadow holding a fish and its own chance of one being a mine, so a generous rod puts a fish under two shadows or all three and a careless one barely puts any — while fishing **by hand** plays the server's pond odds, where one shadow in three holds the fish. Press the shadow you think it is — the buttons are numbered left to right — and you have fifteen seconds before the shadows drift apart. Get it right and what you hooked goes in the bucket; get it wrong and you may pull up an Old Boot, which costs you a slot, or hit a **Mine**, which takes your rod and sends you to `/fishing shop` — or takes **5% of your pocket** instead, if you are fishing by hand and have no rod for it to take. Either way the card tells you where the fish was — and a rod built to fill the water can hold one under more than one shadow, so it names them all — and keeps it there on a dimmed **Last cast** line until you cast again, so the next guess is a better one. You have five **slots** — your own pockets until you are carrying a bucket, and then as many as the bucket itself holds, because a bucket is its own size rather than an addition to the pockets, the same as the rod and the box — and every catch is a real length: anything over 25cm takes two of them, so a metre of Murray cod is a decision about what to keep — and the card names each catch with its size so you can see it filling. Press **Return to shore** to take the coins for everything in there. Every cast costs a bait and one use of your rod: **a rod lasts as many casts as the rod you own says it does, a bait box holds as much as the box you own says it does, and mending that rod costs the price on the rod itself** — the shop's items carry their own numbers, so a longer rod and a bigger box are exactly what you paid for, and a bigger rod may cost more to keep in shape. The **Refill bait** button fills whichever box you are carrying at the server's per-bait price, and **Mend rod** charges what the rod in your hands says. `/fishing shop` is how you keep going, and both are bought with coins — a cast that finds nothing, or one nobody picks in time, costs the bait and no more. **A rod, a bucket and a bait box are items you carry**, and a member carrying no rod fishes by hand: ten casts before your hands need a three-minute rest, every catch worth a quarter of what a rod would have paid, and no bait spent at all — unless the server has turned bare-handed fishing off, in which case the tackle shop is the way in. **The tackle shop also sells whatever your server has put on its shelves** — up to three items from the main shop's catalog, a rod or a bucket among them — and buying one of those works exactly like the main shop: the same price, the same quantities, the same receipt, and the item lands in your inventory where you carry it. The card names the rod and the bucket you are carrying — whatever your server called them — and shows your bait and the room you have as it goes. When you are done, press **Stop fishing**: it lands whatever is in the bucket on the way out — so stopping never costs you coins — and takes the card away, which frees the channel for a fresh one. Until you stop, that card is your one line in that channel.

If you carry several of the same tackle kind, only the rod with the most casts, the bait box with the most capacity and the bucket with the most slots work. Weaker items stay in your inventory and do not stack. If your current trip was already over that bucket's limit, you can still land every catch you earned, but cannot add another until there is room.



**Heists** need a crew of at least four members who can each cover the stake, and the host has sixty seconds to launch once the crew is assembled. A bigger crew improves the odds up to a point, every member stakes the same amount, and the launch re-checks that each of them can still afford it — so spending your coins while the crew is waiting will drop you from the run. A failed heist forfeits the stake. Press **Join crew** to join and **Leave crew** to drop out again — leaving costs you nothing, because nothing is staked until the host launches. If the **host** leaves, the whole call closes: nobody else can launch it, and no coins were ever at risk.

**A heist aimed at a member** — `/heist user:` — is the one thing that takes from a **bank**. The crew, the stake, and the odds are the same as any other heist; what a win pays out of is the target's bank rather than the house, so a well-banked member is worth aiming at and a thin one is refused outright. The share of the bank and the cap on it are server settings: the crew is shown the bank's size and what they would each clear before anybody joins. A failed raid takes nothing from the target and costs the crew their stake, and a target who empties their bank during the sixty seconds calls the whole thing off. Whatever happens, the member you aimed at is told.

**Blackjack** holds your stake while the hand is open. A **blackjack** is an ace with a ten-value card on your **first two cards**, and it beats a 21 made with more — so if the dealer's 21 arrived on two cards, a 21 you built with three loses, and the card says so rather than only naming the winner. Two 21s that are both made (three cards or more) push, and your stake comes back. Run `/blackjack` with no `bet:` to open the table card first: it lists the table's rules and what each hand pays, offers a table to pick from, and asks for your bet when you press **Start Game**. Two tables are offered — a low-stakes table, and a high-stakes table that unlocks as you settle hands. **Split** is offered when your first two cards are a **pair** — two cards of the same **value**, so two eights, a ten and a king, or a jack and a queen all count — and it doubles what is on the table: it takes a second stake the same size as your bet, separates the pair into two hands, gives each of them its own card, and then plays them one at a time against the same dealer. The card names each hand and says what each of them did. A split **ace takes one card and stops**, and a 21 on a split hand pays even money rather than the blackjack rate — the blackjack was the hand you split. One split per table, and no surrender once you have split. The server can turn splitting off, and the table card says whether it is on. You can only have one table at a time — and a **party table counts as a table**, so a hand at one blocks the other until it is played out or you leave: if you run `/blackjack` again while one is open, the bot tells you where it is and gives you a button to close it and take your stake straight back, instead of making you wait out the ten minutes. Only you can close your own table — a staff member can too, but nobody else's press will do it. A table nobody has touched for ten minutes is closed and the stake goes back to you rather than being lost. When a hand finishes the card stays put and offers **Play again** — another hand on the same message at the same bet — and **Change bet**, which reopens the bet box with your last bet filled in so you can stake a different amount without leaving the card. A card you have finished with clears itself away ten minutes after the hand ended, so the channel does not fill up with tables that look playable, and a hand you were in the middle of survives a restart of the bot.

**Blackjack party** is the same game at a table with other people. Open one with `/blackjackparty <bet>` — you choose your own bet, and anyone who joins chooses theirs. Once two players are in, the host presses **Start** and everyone is dealt their starting cards: the dealer's hand and the shoe are shared, but every player has their own hand and their own stake. Play then goes one player at a time, in turn, and each player plays their whole hand out before the table moves on — take as many **Hit**s as you like until you **Stand** or bust. **Double down** puts a second stake of your own coins on your own hand, takes one more card and ends your turn; it is only offered on your first two cards. **Surrender** before you act on your hand and half your stake comes straight back — the other half is what the hand cost you. **Split** is offered when your first two cards are a pair — two cards of the same value — and the server keeps the rule: it takes a second stake of the same size, gives each card its own hand and its own card, and you play the two one at a time before the table moves on. A split ace takes one card and stops, and a 21 on a split hand pays even money rather than the blackjack rate, because the blackjack was the hand you split. You cannot surrender once you have split. Watch for the arrow marking whose turn it is. You have a minute; a turn that runs out stands you automatically, so nobody can hold up the table. Press **Leave** before the deal and your stake comes straight back — after it, play the hand out and it settles itself. The host can **Cancel** the whole table, which refunds everyone's stake; if the host has gone quiet a staff member can cancel it instead, and a table nobody starts within five minutes refunds itself. When the round is over the card stays put and becomes the next round's table, and for **thirty seconds** it keeps the seats that round was played in. **Play again** puts you straight back at the bet you played, in one press with no box to fill, and the last player the table is waiting on **deals the round** — so playing another hand with the same people and the same stakes needs nobody to press **Start**. **Join** is the button beside it that always asks for a bet, which is how you get in for the first time or play this round for something different — the box comes up holding what you last played for, and changing it is fine, it is only a suggestion. If you are not playing this one, press **Leave**: that takes you off the wait so the rest are dealt straight away, and there is nothing to refund because you had not taken a seat. When the thirty seconds are up the round starts with whoever came back; if fewer than two did, the table goes back to being an ordinary lobby with **Join**, **Leave**, and **Start** on it.


**History** keeps your last 20 economy movements: daily and work rewards, bank moves and interest, payments, gamble results, robs and the fines they can cost, heist outcomes, **bank raids** — the crew's payout and, for the member who was aimed at, what left their bank — blackjack hands, and shop purchases. Each entry shows the amount, what caused it, your wallet afterwards, and when it happened. Older entries drop off as new ones arrive.

## Shop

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

## Jail and bail

Available when the server runs the jail features:

- **`/jail`** — your sentence and how much of it is left. Add `user:` to check another member.
- **`/bail`** — pay the configured bail to release yourself, or another member with `user:`, if you meet the server's requirements.
- **`/use item: user: reason:`** — spend an item from your inventory, targeting another member when the item allows it. A jail token is spent the same way; if you own exactly one you can leave `item:` off and it is chosen for you.

Sentences, immunity, token effects, and the bail cost are server settings. The bot tells you when a sentence starts and ends, by DM or in a channel, depending on how the server has set its notices.

## Roles and verification

- **Role menus** — use the buttons, dropdown, or reactions on the panel the server posted. A menu offers at most 25 roles, and the server can cap how many you may take from it or require you to hold a particular role before you may pick any.
- **Verification** — press the button on the verification panel. Many servers give you a restricted role until you do, then swap it for full access.
- Some role grants and role-appearance controls are limited to approved roles. If a role or panel won't respond for you, ask staff rather than looking for a way around it.

## Your settings

- **`/mysettings`** — the hub for the things the bot does for *you*: your mention reaction, your birthday, your gaming links, your gaming visibility and alerts, and your name colour, each shown with what it is set to right now. The top of it is your own numbers — your level and rank, your wallet and bank, what you are holding and how many effects are running, your daily streak, whether you are in jail, and your warnings — and **Inventory**, **Progress**, and **History** open those panels without leaving the hub. It needs no permission, it is private to you, and a setting the server has switched off is still listed with the reason on it rather than disappearing.
- **Mention reaction** — pick one emoji and the bot adds it whenever a message mentions you. Nothing is added until you pick one, picking another replaces it, and **Clear reaction** removes it. Some servers keep this to certain roles, or sell it as a shop item; if you are not allowed to use it, the panel tells you which role is needed instead of failing quietly.
- **Set birthday** — save your birthday as `MM-DD`, such as `04-23`. Only the month and day are stored: the year is never asked for and never saved. **`/birthday set date:`** and **`/birthday remove`** do the same thing if you prefer the commands.
- **Shop discounts** — a role the server gives you can make every shop purchase cheaper, and a coupon code takes more off. **`/shop coupon:CODE`** redeems a code, and the discount it gives is spent on your next purchase. `/shop` says what your discount is before you buy anything, and the receipt tells you what you saved. Coupons and roles add together, up to a cap the server sets.
- **Name colour** — pick one of the server's colour roles and your name is shown in it. Picking a colour gives you that role and takes the others off, and **Remove colour** takes it off again. Your colour comes from the role itself, so what the menu shows is what Discord shows. If the server has not set the colour roles up yet, or keeps this to certain roles, the panel says so instead of offering a menu that would not work.
- **Notifications** — the bot can direct-message you when something happens to you: a robbery, a landmine going off, a heist settling, a payment or a gift arriving, a jail notice, a boost someone gave you, or your locked nickname being put back. Untick any of them here and they stop reaching you, while everyone else's stay as they are. The server decides how each one is sent, so this only narrows what reaches **you** — and a notice the server has switched off stays off.
- **Gaming links** — put your PlayStation, Nintendo, Roblox, Epic, or Riot handle on your own `/info user` profile, or one link of your own, and choose whether the profile shows them at all. **Hide from profile** keeps everything you typed, so turning it back on restores it. Handles are shown as plain text, so a gamertag never turns into a link. **Steam** and **Xbox** are in the same list: pick one and press **Set link** — Steam asks for your profile address or ID, and Xbox gives you a short code to type at Microsoft's sign-in page — and **Clear link** removes it. Those two go through the same flows `/gaming link` uses, so there is only ever one link per account and the row cannot disagree with `/gaming`. Removing one asks first, because the cached progress goes with it.

## Your profile and the server

- **`/info server`** — server details.
- **`/info user`** — details about a member; yourself if you leave `user:` out.
- **`/info avatar`** — an avatar, at full size.
- **`/birthday set date:`** — save your birthday as `MM-DD`, such as `04-23`. Only the month and day are stored: the year is never asked for and never saved. **`/birthday remove`** clears it again.
- **`/birthday today`** — whose birthday it is today, when the server has birthdays switched on.
- **`/invites user`** — how many members someone has invited, when the server tracks invites.
- **`/invites leaderboard`** — the invite leaderboard.
- **`/remind set amount: unit: text:`** — the bot sends you a direct message about it later, from a minute up to 30 days away. `/remind list` shows what you have pending with the id for each one, and `/remind cancel id:` removes one. Reminders are private: nothing is ever posted in a channel, and nobody else can see or cancel yours. You can keep 10 at a time.

## Games and community

- **`/game coinflip call:`** — call heads or tails.
- **`/game trivia`** — answer a quick question.
- **`/game rps choice:`** — throw rock, paper, or scissors against the bot; only you see the result.
- **`/rps user:`** — challenge another member to a best-of-five duel; picks stay hidden until both are in, and first to 3 wins.
- **Polls** — `/poll create question: option-one: option-two:` takes up to five options, plus an optional `duration:` in minutes if you want it to close itself. Without a duration, close it early with `/poll close message-id:`. Whoever posted the poll can close it, and so can staff. The final result names a winner when one option leads.
- **Suggestions** — `/suggest submit suggestion:` posts your idea; add `anonymous: true` to keep your name off it. Staff approve or deny with an optional note, and some servers open a thread first so the suggestion can be discussed. In a server that keeps its suggestions channel to suggestions, anything else you type there is removed with a short explanation and the bot posts the suggestion for you — the channel's purpose does not change depending on who is typing.
- **Giveaways** — press the entry button on the post. The server can require a role, a minimum level, or a minimum account age to enter. Winners are drawn when the giveaway ends, and staff can reroll them.
- **Events and daily questions** — watch the channels the server has pointed them at; announcements and questions are posted there.
- **Starboard** — a message that collects enough stars is reposted to the starboard channel. The server sets how many stars that takes.
- **FAQ and sticky messages** — the bot may answer a set trigger phrase automatically, and may keep a message at the bottom of a channel by reposting it as the conversation moves on.
- **`/snipe`** — see the message someone just deleted, or what it said before it was edited with `kind:edited`. Only you see the result unless you add `public:true`, and it only works in the channel where it happened, so it never shows you a channel you weren't in. It remembers just the last few changes in each channel, and only until the bot restarts.
- **Counting channel** — if the server has one, post the next number in sequence. A correct number moves the chain on; a wrong one is deleted and the chain starts again at 1, so watch the number before you post. You can't count twice in a row, and every hundred gets a small celebration. Counts don't earn XP or coins.

## Playing PEAK

If the server has the PEAK module on and you play **PEAK**, you can have your sessions show up here:

- **`/peak link`** — gives you one line to paste into the PeakBridge mod's config. Paste it, then launch the game.
- **`/peak name`** — sets the PEAK name the board shows next to your Discord mention. Leave it out to go back to whatever name your mod reports.
- **`/peak hide`** and **`/peak show`** — keep yourself off the session board, or put yourself back. Hidden means hidden: your line disappears and you are not counted, but your own `/peak status` still works.
- **`/peak status`** — what the bot last heard from your mod: the area, how many players, whether you are hosting, and when.
- **`/peak unlink`** — stops it and deletes what was stored.

Your Discord tag and your PEAK name are different things, so the board shows both: `**BeamingOnCapz** (@you)`. The name comes from your mod unless you set one with `/peak name`.

The mod reports the area you are in, the player count, and whether you are hosting. It never sends chat, and nothing you do in PEAK earns XP, coins, or roles here — it is a way to show what you are playing, not a reward.

If the server has a session board channel, your run appears there while you play: one message the bot keeps up to date, rather than a post per event. It shows where you are, how high you have got, how far into the current biome that is, how long you have been going, and whether you are passed out or dead. It clears a few minutes after your game stops reporting.

If the server sets a PEAK role, the board may carry a **Ping the role** button, depending on how staff set it up. The member whose run opened the board can press it once to call everyone in; nobody else can, and it disappears once it has been used. Some servers ring the role automatically when a run starts instead, in which case there is no button.

### Installing the PeakBridge mod

Staff share the mod as a zip. To install it:

1. **BepInEx first.** In Thunderstore Mod Manager (or r2modman), create or open a **PEAK** profile and install **BepInExPack_PEAK** if it is not there already.
2. **Add the mod.** Either import the zip with *Import local mod*, or unzip it and put `beamingoncapz.PeakBridge.dll` into the profile's `BepInEx/plugins` folder.
3. **Launch PEAK once, then close it.** That first run is what creates `BepInEx/config/beamingoncapz.PeakBridge.cfg`.
4. **Run `/peak link`** here. It gives you one line to paste into that config file — the URL carries your install token, so there is nothing else to copy. It is a secret: do not share it.
5. **Launch the game again.** The mod reports itself the moment it loads, and `/peak status` confirms the bot is hearing you.

`ShareLobby` is off by default. Turn it on under `[Privacy]` in the same file if you want your room code and lobby on the session board. If the bot stops seeing you after a while, check that `Enabled` is still `true` and that the token has not been replaced by a newer `/peak link`.

If you want people to be able to jump into your run from the board, turn on `ShareLobby` under `[Privacy]` in the mod's config file. It shares the room code the game shows — the one you would read out to a friend — and the Steam lobby id, when the server has set up a join link. It is off by default, and turning it off again stops both being sent.

If you would rather not appear on the board at all, `/peak hide` is enough — or turn off `SharePresence` under `[Privacy]`, which does the same thing from the mod. Either one keeps you off the board while `/peak status` still works for you.

## Xbox and Steam progress

If the server has turned this on, you can link an Xbox or Steam account and the bot will keep an eye on your achievements. Use `/gaming link provider:` — pick **Xbox** or **Steam** — or the **Gaming links** row in `/mysettings`, which opens the same two flows without leaving the panel.

- **Xbox** replies with a short code and a link to Microsoft's sign-in page. Open it, type the code, sign in with the account that owns your Xbox profile, then press **I have signed in** on the bot's message. The code expires after a few minutes; if it does, run the command again. The bot never sees your password, and nothing is read until you finish.
- **Steam** needs no sign-in. Pass your profile address or SteamID64 as `profile:` — for example `https://steamcommunity.com/id/yourname`. Your Steam profile's **Game details** have to be public, or the bot will tell you it cannot read your games.

The first check after linking is only a starting point: everything you have already earned is recorded quietly so you are not buried in announcements for old achievements. After that, new unlocks can be announced in the server's channel, one message per check.

Two things are yours to decide, and both are off until you turn them on:

- `/gaming notify enabled:true` — your new achievements may be announced. Even then, the server has to have an announcement channel configured; if it does not, the bot says so when you turn this on.
- `/gaming visible enabled:true` — you appear on `/gaming leaderboard`. Until then you are invisible to it, and turning it back off removes you again.

Both are also switches in `/mysettings` — **Gaming alerts** and **Gaming visibility** — which show what each account you have linked is set to and flip them all together, so you do not have to leave the hub to change them.

`/gaming status` shows what you have linked, your score, whether announcements and the leaderboard are on, your most recent unlocks, and the games you are closest to finishing. It also has **buttons**: **Check now** looks for new achievements straight away, **Announcements** and **Leaderboard** switch those on and off without typing a command, and **Unlink** asks you to confirm before it removes anything. They only work for you — if someone else presses a button on your card, the bot refuses.

Besides individual achievements, the bot may announce a **round gamerscore** (every 5,000 points), a game you have **finished** completely, and a game you have **just started**. The first time it reads your account it announces none of this — only what happens from then on. If the server has turned on weekly summaries, you will get a short recap of the last seven days instead of a message per unlock.

If the server keeps a **progress board**, that is just `/gaming leaderboard` as a message it keeps up to date in a channel — and it shows the same people, so it lists you only if you opted in. The server may also tie **roles** to score thresholds: reach the number and you get the role on the next check, quietly. The bot never takes such a role away, and staff manage which thresholds exist.

`/gaming sync` checks right away instead of waiting for the next sweep. `/gaming unlink provider:` removes an account and everything the bot cached for it — and if you link again later, it starts fresh rather than announcing your back catalogue.

If your link needs attention — a sign-in that has expired, or a Steam profile that went private — `/gaming status` says so, the bot sends you a direct message about it, and linking again fixes it. If you leave it for a month the bot drops the link and its cached progress rather than keeping it indefinitely.

## Support tickets

If the server has a ticket panel, press its button to open a private channel for you and the staff. Use the ticket's close controls when your issue is sorted.

Closing a ticket may save an HTML transcript for staff. A transcript covers up to the last 500 messages, and if the history can't be read the bot says so rather than quietly saving an empty file.

For a report, a question about this server, or a problem with the bot, use the server's support channel or ticket process rather than messaging staff at random.

## Reporting a message

Use **`/report`** to flag a message for the staff team. Say what staff should look at in `reason:`, then paste the message link into `message:` — or just its id if it was posted in the channel you're typing in. If there's no message to point at — someone is being unpleasant in direct messages, for example — use `user:` instead and describe what happened.

The message's text and any attachment links are copied into the staff panel when you file the report, so it still says something even if the message is deleted afterwards. Only you see the confirmation; the staff panel is posted where you can't see it, so reporting someone is not a public accusation. You can't report yourself, you can't have more than one report waiting at a time, and filing is limited to a few reports per ten minutes. You don't get told the outcome, but staff can see everything you pointed at.

## Appealing a ban

If you are banned from a server, **`/appeal`** is how you ask for it to be lifted. Because a ban stops you using commands in that server, this command also works in a direct message with the bot — there, name the server with `server:` (turn on Developer Mode in Discord's settings, right-click the server, and choose **Copy Server ID**).

You fill in a short form explaining your side, and it is posted to that server's staff, who either accept it (lifting the ban) or deny it. You are told the outcome by direct message. Only one appeal can be waiting at a time, and you can only appeal if you are actually banned.

## Moderation and rules

CosmicBot gives staff warnings, timeouts, kicks, bans, and automatic filters. These are moderation tools rather than member commands, so you may never see them used and the bot won't discuss them with you.

Warnings are counted: by default a member is timed out at three and kicked at five, though the server can change those numbers. If you think an action against you was a mistake, use the server's appeal process rather than arguing it out in public channels.

A server can also **lock nicknames**. If yours is locked — because you hold the server's lock role, or because staff held you to a name — changing it in Discord will appear to work and then change back, and the bot will message you to say why. That is the only way Discord allows it: a role can be given permission to change nicknames but never denied it, so the bot puts the name back instead. Ask a member of staff if the name needs to change; they can set a new one for you.

## What the bot stores

The bot keeps what its features need: server settings, your XP and level, economy balances, shop inventory and active effects, poll and giveaway records, warnings, moderation cases, temporary actions, and jail records. If you save a birthday, only the month and day are kept — never the year. If you save gaming links, the handles you typed are kept until you clear them, and **Hide from profile** only hides them: it does not delete them, so `/mysettings` → **Clear link** is what removes a value for good. It does not save message text for leveling.

If you link an Xbox or Steam account, the bot keeps the link, the public profile details it read, and the achievements it has seen. For Xbox it also keeps an encrypted sign-in token — the one credential it stores, encrypted so a copy of the database alone cannot be used as you — because that is what lets it check again without asking you to sign in every time. `/gaming unlink` deletes all of it, and so does the bot leaving the server.

Event logs are separate from that. Depending on what the server has configured and what Discord makes available, logs may include message edits and deletions, moderation actions, and other activity. Staff choose those destinations and are responsible for how the records are handled.

## When something doesn't work

**A command isn't in `/help`.** Its module is probably off in this server, or it isn't one you're meant to have.

**A button or dropdown does nothing.** Use the most recent panel the server posted — if a panel was replaced, or its message was deleted, the old buttons stop working. If the newest one is dead too, tell staff which channel and which panel you used.

**A role or reward never arrived.** It may be restricted, the bot may not have permission to hand it out, or the role may sit above the bot's own highest role. Staff can check the configuration; there is nothing to fix from your side.

**You need help with a punishment or your account.** Use the server's ticket or appeal process if it has one.

---

*CosmicBot is configured separately in every server, so not every command or feature here will exist where you are. `/help` shows what does, and the server's staff can explain the rest.*
