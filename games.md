---
layout: guide
title: "Games and fishing"
order: 3
summary: "Pick a quick game, go fishing, or open a table with friends."
permalink: /games.html
---

## Play something quick

Try `/game trivia` for a question. To play rock, paper, scissors with a friend, run `/rps`, choose their name, and submit the command. The first player to win three rounds takes the match.

## Make your first catch

1. Run `/fish` in a channel with fishing enabled.
2. When the shadows appear, choose a numbered button. They run from left to right.
3. Choose **Return to shore** to sell your catch. If you run low on bait or your rod needs repairs, open `/fishing shop`.

## Join a blackjack table

Run `/blackjack` to see the table rules before choosing a bet. In a hand, **Hit** takes another card and **Stand** keeps your total. Aim to beat the dealer without going over 21. Your bet uses coins from your wallet.

For multiplayer, open `/blackjackparty` with a bet. Friends choose **Join** and enter their own bets. Once two players are seated, the host can press **Start**.

## Rules and other activities

<details markdown="1">
<summary>Fishing gear, catches, and hazards</summary>

| Command | What it does |
| --- | --- |
| **`/fish`** | Fish from a card posted in the channel, where anyone can watch it. |
| **`/fishing shop`** | Buy bait and mend your rod with coins. |

**Fishing** is off unless the server has turned it on. `/fish` posts one public card and casts from it: a pond appears with three shadows under the water, and what is under them depends on what you are fishing with — **a rod decides it**, because the server builds each rod with its own chance of a shadow holding a fish and its own chance of one being a mine, so a generous rod puts a fish under two shadows or all three and a careless one barely puts any — while fishing **by hand** plays the server's pond odds, where one shadow in three holds the fish. Press the shadow you think it is — the buttons are numbered left to right — and you have fifteen seconds before the shadows drift apart. Get it right and what you hooked goes in the bucket; get it wrong and you may pull up an Old Boot, which costs you a slot, or hit a **Mine**, which takes your rod and sends you to `/fishing shop` — or takes **5% of your pocket** instead, if you are fishing by hand and have no rod for it to take. Either way the card tells you where the fish was — and a rod built to fill the water can hold one under more than one shadow, so it names them all — and keeps it there on a dimmed **Last cast** line until you cast again, so the next guess is a better one. You have five **slots** — your own pockets until you are carrying a bucket, and then as many as the bucket itself holds, because a bucket is its own size rather than an addition to the pockets, the same as the rod and the box — and every catch is a real length: anything over 25cm takes two of them, so a metre of Murray cod is a decision about what to keep — and the card names each catch with its size so you can see it filling. Press **Return to shore** to take the coins for everything in there. Every cast costs a bait and one use of your rod: **a rod lasts as many casts as the rod you own says it does, a bait box holds as much as the box you own says it does, and mending that rod costs the price on the rod itself** — the shop's items carry their own numbers, so a longer rod and a bigger box are exactly what you paid for, and a bigger rod may cost more to keep in shape. The **Refill bait** button fills whichever box you are carrying at the server's per-bait price, and **Mend rod** charges what the rod in your hands says. `/fishing shop` is how you keep going, and both are bought with coins — a cast that finds nothing, or one nobody picks in time, costs the bait and no more. **A rod, a bucket and a bait box are items you carry**, and a member carrying no rod fishes by hand: ten casts before your hands need a three-minute rest, every catch worth a quarter of what a rod would have paid, and no bait spent at all — unless the server has turned bare-handed fishing off, in which case the tackle shop is the way in. **The tackle shop also sells whatever your server has put on its shelves** — up to three items from the main shop's catalog, a rod or a bucket among them — and buying one of those works exactly like the main shop: the same price, the same quantities, the same receipt, and the item lands in your inventory where you carry it. The card names the rod and the bucket you are carrying — whatever your server called them — and shows your bait and the room you have as it goes. When you are done, press **Stop fishing**: it lands whatever is in the bucket on the way out — so stopping never costs you coins — and takes the card away, which frees the channel for a fresh one. Until you stop, that card is your one line in that channel.

If you carry several of the same tackle kind, only the rod with the most casts, the bait box with the most capacity and the bucket with the most slots work. Weaker items stay in your inventory and do not stack. If your current trip was already over that bucket's limit, you can still land every catch you earned, but cannot add another until there is room.

</details>

<details markdown="1">
<summary>Coin flips and blackjack rules</summary>

| Command | What it does |
| --- | --- |
| **`/gamble amount:`** | Bet coins on a coin flip. |
| **`/blackjack [bet] [table]`** | Play a hand against the dealer in the channel. Leave `bet` out to open the table card first, where you choose the table and enter your bet. A refusal about your own coins — a bet your wallet cannot cover — arrives privately rather than in the channel, and no card is posted for it. |
| **`/blackjackparty <bet> [table]`** | Open a multiplayer blackjack table other members can join. Each player brings their own bet, everyone plays in turn against the one dealer, and each hand settles on its own stake. |

**Blackjack** holds your stake while the hand is open. A **blackjack** is an ace with a ten-value card on your **first two cards**, and it beats a 21 made with more — so if the dealer's 21 arrived on two cards, a 21 you built with three loses, and the card says so rather than only naming the winner. Two 21s that are both made (three cards or more) push, and your stake comes back. Run `/blackjack` with no `bet:` to open the table card first: it lists the table's rules and what each hand pays, offers a table to pick from, and asks for your bet when you press **Start Game**. Two tables are offered — a low-stakes table, and a high-stakes table that unlocks as you settle hands. **Split** is offered when your first two cards are a **pair** — two cards of the same **value**, so two eights, a ten and a king, or a jack and a queen all count — and it doubles what is on the table: it takes a second stake the same size as your bet, separates the pair into two hands, gives each of them its own card, and then plays them one at a time against the same dealer. The card names each hand and says what each of them did. A split **ace takes one card and stops**, and a 21 on a split hand pays even money rather than the blackjack rate — the blackjack was the hand you split. One split per table, and no surrender once you have split. The server can turn splitting off, and the table card says whether it is on. You can only have one table at a time — and a **party table counts as a table**, so a hand at one blocks the other until it is played out or you leave: if you run `/blackjack` again while one is open, the bot tells you where it is and gives you a button to close it and take your stake straight back, instead of making you wait out the ten minutes. Only you can close your own table — a staff member can too, but nobody else's press will do it. A table nobody has touched for ten minutes is closed and the stake goes back to you rather than being lost. When a hand finishes the card stays put and offers **Play again** — another hand on the same message at the same bet — and **Change bet**, which reopens the bet box with your last bet filled in so you can stake a different amount without leaving the card. A card you have finished with clears itself away ten minutes after the hand ended, so the channel does not fill up with tables that look playable, and a hand you were in the middle of survives a restart of the bot.

**Blackjack party** is the same game at a table with other people. Open one with `/blackjackparty <bet>` — you choose your own bet, and anyone who joins chooses theirs. Once two players are in, the host presses **Start** and everyone is dealt their starting cards: the dealer's hand and the shoe are shared, but every player has their own hand and their own stake. Play then goes one player at a time, in turn, and each player plays their whole hand out before the table moves on — take as many **Hit**s as you like until you **Stand** or bust. **Double down** puts a second stake of your own coins on your own hand, takes one more card and ends your turn; it is only offered on your first two cards. **Surrender** before you act on your hand and half your stake comes straight back — the other half is what the hand cost you. **Split** is offered when your first two cards are a pair — two cards of the same value — and the server keeps the rule: it takes a second stake of the same size, gives each card its own hand and its own card, and you play the two one at a time before the table moves on. A split ace takes one card and stops, and a 21 on a split hand pays even money rather than the blackjack rate, because the blackjack was the hand you split. You cannot surrender once you have split. Watch for the arrow marking whose turn it is. You have a minute; a turn that runs out stands you automatically, so nobody can hold up the table. Press **Leave** before the deal and your stake comes straight back — after it, play the hand out and it settles itself. The host can **Cancel** the whole table, which refunds everyone's stake; if the host has gone quiet a staff member can cancel it instead, and a table nobody starts within five minutes refunds itself. When the round is over the card stays put and becomes the next round's table, and for **thirty seconds** it keeps the seats that round was played in. **Play again** puts you straight back at the bet you played, in one press with no box to fill, and the last player the table is waiting on **deals the round** — so playing another hand with the same people and the same stakes needs nobody to press **Start**. **Join** is the button beside it that always asks for a bet, which is how you get in for the first time or play this round for something different — the box comes up holding what you last played for, and changing it is fine, it is only a suggestion. If you are not playing this one, press **Leave**: that takes you off the wait so the rest are dealt straight away, and there is nothing to refund because you had not taken a seat. When the thirty seconds are up the round starts with whoever came back; if fewer than two did, the table goes back to being an ordinary lobby with **Join**, **Leave**, and **Start** on it.

</details>

<details markdown="1">
<summary>Games and community</summary>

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

</details>
