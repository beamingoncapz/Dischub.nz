---
layout: guide
title: "Help and privacy"
order: 6
summary: "Find a missing command or get help from your server staff."
permalink: /support.html
---

## A command is missing

Run `/help` in the server where you want to use it. If a friend can see a command and you can't, check that you're in the same server and channel. Staff can tell you whether a feature is enabled or needs a role.

## Contact staff

- **Need a private conversation?** Find your server's ticket panel and press its button. Dischub opens a private channel with staff.
- **Reporting a message?** Copy its message link, run `/report`, paste it into the message field, and explain what staff should review.
- **Appealing a ban?** Send `/appeal` in a direct message to Dischub and provide the server ID. The form goes to that server's staff.

## Support and data details

<details markdown="1">
<summary>Support tickets</summary>

If the server has a ticket panel, press its button to open a private channel for you and the staff. Use the ticket's close controls when your issue is sorted.

Closing a ticket may save an HTML transcript for staff. A transcript covers up to the last 500 messages, and if the history can't be read the bot says so rather than quietly saving an empty file.

For a report, a question about this server, or a problem with the bot, use the server's support channel or ticket process rather than messaging staff at random.

</details>

<details markdown="1">
<summary>Reporting a message</summary>

Use **`/report`** to flag a message for the staff team. Say what staff should look at in `reason:`, then paste the message link into `message:` — or just its id if it was posted in the channel you're typing in. If there's no message to point at — someone is being unpleasant in direct messages, for example — use `user:` instead and describe what happened.

The message's text and any attachment links are copied into the staff panel when you file the report, so it still says something even if the message is deleted afterwards. Only you see the confirmation; the staff panel is posted where you can't see it, so reporting someone is not a public accusation. You can't report yourself, you can't have more than one report waiting at a time, and filing is limited to a few reports per ten minutes. You don't get told the outcome, but staff can see everything you pointed at.

</details>

<details markdown="1">
<summary>Appealing a ban</summary>

If you are banned from a server, **`/appeal`** is how you ask for it to be lifted. Because a ban stops you using commands in that server, this command also works in a direct message with the bot — there, name the server with `server:` (turn on Developer Mode in Discord's settings, right-click the server, and choose **Copy Server ID**).

You fill in a short form explaining your side, and it is posted to that server's staff, who either accept it (lifting the ban) or deny it. You are told the outcome by direct message. Only one appeal can be waiting at a time, and you can only appeal if you are actually banned.

</details>

<details markdown="1">
<summary>Moderation and rules</summary>

Dischub gives staff warnings, timeouts, kicks, bans, and automatic filters. These are moderation tools rather than member commands, so you may never see them used and the bot won't discuss them with you.

Warnings are counted: by default a member is timed out at three and kicked at five, though the server can change those numbers. If you think an action against you was a mistake, use the server's appeal process rather than arguing it out in public channels.

A server can also **lock nicknames**. If yours is locked — because you hold the server's lock role, or because staff held you to a name — changing it in Discord will appear to work and then change back, and the bot will message you to say why. That is the only way Discord allows it: a role can be given permission to change nicknames but never denied it, so the bot puts the name back instead. Ask a member of staff if the name needs to change; they can set a new one for you.

</details>

<details markdown="1">
<summary>What the bot stores</summary>

The bot keeps what its features need: server settings, your XP and level, economy balances, shop inventory and active effects, poll and giveaway records, warnings, moderation cases, temporary actions, and jail records. If you save a birthday, only the month and day are kept — never the year. If you save gaming links, the handles you typed are kept until you clear them, and **Hide from profile** only hides them: it does not delete them, so `/mysettings` → **Clear link** is what removes a value for good. It does not save message text for leveling.

If you link an Xbox or Steam account, the bot keeps the link, the public profile details it read, and the achievements it has seen. For Xbox it also keeps an encrypted sign-in token — the one credential it stores, encrypted so a copy of the database alone cannot be used as you — because that is what lets it check again without asking you to sign in every time. `/gaming unlink` deletes all of it, and so does the bot leaving the server.

Event logs are separate from that. Depending on what the server has configured and what Discord makes available, logs may include message edits and deletions, moderation actions, and other activity. Staff choose those destinations and are responsible for how the records are handled.

</details>

<details markdown="1">
<summary>When something doesn't work</summary>

**A command isn't in `/help`.** Its module is probably off in this server, or it isn't one you're meant to have.

**A button or dropdown does nothing.** Use the most recent panel the server posted — if a panel was replaced, or its message was deleted, the old buttons stop working. If the newest one is dead too, tell staff which channel and which panel you used.

**A role or reward never arrived.** It may be restricted, the bot may not have permission to hand it out, or the role may sit above the bot's own highest role. Staff can check the configuration; there is nothing to fix from your side.

**You need help with a punishment or your account.** Use the server's ticket or appeal process if it has one.

</details>
