---
layout: guide
title: "Profile and levels"
order: 4
summary: "Find your progress, pick your roles, and choose your notifications."
permalink: /profile.html
---

## See your progress

Run `/rank` to see your level, the XP you need for the next one, and any rewards your server offers. Open `/leaderboard` to see how you compare. Your server chooses which channels and activities earn XP.

## Make your profile yours

Open `/mysettings` and choose an available option, such as your name colour, birthday, or notifications. Run `/info user` without selecting anyone to view your own profile.

## Get access to the server

If you can only see a few channels, look for a welcome or verification panel and press its verification button. If your server has a role menu, use its buttons or dropdown to choose your roles.

## Profile and role details

<details markdown="1">
<summary>Levels and XP</summary>

- **`/rank`** — your progress panel: your level and XP multiplier, how much XP the next level needs, and every milestone the server has set up, ticked as you reach it. Its buttons open the **shop**, the **leaderboard**, and your own level-up notification switches (server and DM). Add `user:` to look someone else up, or `private: true` to keep the result to yourself.
- **`/leaderboard`** — the server's XP leaderboard.

XP comes from eligible message and voice activity, subject to the rates, cooldowns, multipliers, and excluded channels the server has set. Voice XP needs other eligible members in the channel with you: bots, the AFK channel, and muted or deafened members don't count. When you cross a level that has a reward attached, the bot grants it — if a reward role is one the bot isn't allowed to hand out, staff have to sort that out.

</details>

<details markdown="1">
<summary>Roles and verification</summary>

- **Role menus** — use the buttons, dropdown, or reactions on the panel the server posted. A menu offers at most 25 roles, and the server can cap how many you may take from it or require you to hold a particular role before you may pick any.
- **Verification** — press the button on the verification panel. Many servers give you a restricted role until you do, then swap it for full access.
- Some role grants and role-appearance controls are limited to approved roles. If a role or panel won't respond for you, ask staff rather than looking for a way around it.

</details>

<details markdown="1">
<summary>Your settings</summary>

- **`/mysettings`** — the hub for the things the bot does for *you*: your mention reaction, your birthday, your gaming links, your gaming visibility and alerts, and your name colour, each shown with what it is set to right now. The top of it is your own numbers — your level and rank, your wallet and bank, what you are holding and how many effects are running, your daily streak, whether you are in jail, and your warnings — and **Inventory**, **Progress**, and **History** open those panels without leaving the hub. It needs no permission, it is private to you, and a setting the server has switched off is still listed with the reason on it rather than disappearing.
- **Mention reaction** — pick one emoji and the bot adds it whenever a message mentions you. Nothing is added until you pick one, picking another replaces it, and **Clear reaction** removes it. Some servers keep this to certain roles, or sell it as a shop item; if you are not allowed to use it, the panel tells you which role is needed instead of failing quietly.
- **Set birthday** — save your birthday as `MM-DD`, such as `04-23`. Only the month and day are stored: the year is never asked for and never saved. **`/birthday set date:`** and **`/birthday remove`** do the same thing if you prefer the commands.
- **Shop discounts** — a role the server gives you can make every shop purchase cheaper, and a coupon code takes more off. **`/shop coupon:CODE`** redeems a code, and the discount it gives is spent on your next purchase. `/shop` says what your discount is before you buy anything, and the receipt tells you what you saved. Coupons and roles add together, up to a cap the server sets.
- **Name colour** — pick one of the server's colour roles and your name is shown in it. Picking a colour gives you that role and takes the others off, and **Remove colour** takes it off again. Your colour comes from the role itself, so what the menu shows is what Discord shows. If the server has not set the colour roles up yet, or keeps this to certain roles, the panel says so instead of offering a menu that would not work.
- **Notifications** — the bot can direct-message you when something happens to you: a robbery, a landmine going off, a heist settling, a payment or a gift arriving, a jail notice, a boost someone gave you, or your locked nickname being put back. Untick any of them here and they stop reaching you, while everyone else's stay as they are. The server decides how each one is sent, so this only narrows what reaches **you** — and a notice the server has switched off stays off.
- **Gaming links** — put your PlayStation, Nintendo, Roblox, Epic, or Riot handle on your own `/info user` profile, or one link of your own, and choose whether the profile shows them at all. **Hide from profile** keeps everything you typed, so turning it back on restores it. Handles are shown as plain text, so a gamertag never turns into a link. **Steam** and **Xbox** are in the same list: pick one and press **Set link** — Steam asks for your profile address or ID, and Xbox gives you a short code to type at Microsoft's sign-in page — and **Clear link** removes it. Those two go through the same flows `/gaming link` uses, so there is only ever one link per account and the row cannot disagree with `/gaming`. Removing one asks first, because the cached progress goes with it.

</details>

<details markdown="1">
<summary>Your profile and the server</summary>

- **`/info server`** — server details.
- **`/info user`** — details about a member; yourself if you leave `user:` out.
- **`/info avatar`** — an avatar, at full size.
- **`/birthday set date:`** — save your birthday as `MM-DD`, such as `04-23`. Only the month and day are stored: the year is never asked for and never saved. **`/birthday remove`** clears it again.
- **`/birthday today`** — whose birthday it is today, when the server has birthdays switched on.
- **`/invites user`** — how many members someone has invited, when the server tracks invites.
- **`/invites leaderboard`** — the invite leaderboard.
- **`/remind set amount: unit: text:`** — the bot sends you a direct message about it later, from a minute up to 30 days away. `/remind list` shows what you have pending with the id for each one, and `/remind cancel id:` removes one. Reminders are private: nothing is ever posted in a channel, and nobody else can see or cancel yours. You can keep 10 at a time.

</details>
