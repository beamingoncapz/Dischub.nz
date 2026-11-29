---
layout: guide
title: "Game connections"
order: 5
summary: "Connect a game account and control what other members see."
permalink: /connections.html
---

## Xbox and Steam

Open `/mysettings`, choose **Gaming links**, pick **Xbox** or **Steam**, then select **Set link**. For Xbox, finish the code sign-in on Microsoft's page. For Steam, use your profile address or SteamID64.

Linking an account and sharing achievements are separate choices. Use `/gaming visible` to choose whether you appear on the leaderboard and `/gaming notify` to choose whether new achievements can be announced.

## PEAK

PEAK uses the PeakBridge mod. Follow the installation steps below, then use `/peak link` to connect the mod to your Discord account. Keep the configuration line private. Run `/peak status` to see whether Dischub has heard from your game.

## Connection guides

<details markdown="1">
<summary>Playing PEAK</summary>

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

</details>

<details markdown="1">
<summary>Xbox and Steam progress</summary>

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

</details>
