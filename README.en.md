<p align="center">
  <img src="assets/banner-en.svg" alt="SkullBoard · Highlight the best of your chat" width="100%">
</p>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands"><b>Add to Discord</b></a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app/dashboard">Dashboard</a>
  &nbsp;·&nbsp;
  <a href="docs/technical-case-study.md">Technical case study</a>
  &nbsp;·&nbsp;
  <a href="README.md">Español</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstatus&query=%24.bot.guilds&label=servers&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Servers where SkullBoard is installed right now (live data)">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstatus&query=%24.bot.members&label=members&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Total members across those servers (live data)">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstats&query=%24.commands&label=commands&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Available commands (live data)">
  <img src="https://img.shields.io/github/v/release/ParedesYTecho/Skullboard?label=version&color=f2b62a&labelColor=17181b&style=flat-square" alt="Latest published version">
  <br>
  <sub>Live data from the bot. Members add up every server, including bots and people who are in several.</sub>
</p>

SkullBoard is a Discord bot for communities that already use the 💀 reaction as applause. When a message collects enough skulls, the bot copies it into a channel of its own: where the server keeps its best messages. It also keeps score. It knows who has the most skulls, which messages were the most voted this month and this year, and what the current record is.

It started in May 2025 as a personal project and is still running. This repository is its showcase: it explains what the bot does and how it is built. The source code is private.

The website is available in English and Spanish, and the bot answers in each server's language. This page is the English summary.

## How it works

<img src="assets/flujo.svg" alt="Six stages from a reaction to the featured message" width="100%">

Someone reacts to a message with 💀. If the count reaches the threshold the server has set, SkullBoard posts the message in the highlights channel with its author, text, image if any, and a link to the original. Each new skull updates that same post instead of creating another one, and the marker changes from 💀 to ☠️ once the threshold is doubled. If the original message is deleted, the copy is removed too, unless the server chose to keep it.

## What it includes

<table>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-tablon.svg" width="44" alt=""><br><b>Automatic highlights</b><br><sub>Copies messages that reach the threshold. Optional pinning for the most voted.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ranking.svg" width="44" alt=""><br><b>Rankings</b><br><sub>Most voted users and messages for each server: this month, this year or all time. Shows 25 at a time, up to 100 with "Load more".</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ajustes.svg" width="44" alt=""><br><b>Per-server settings</b><br><sub>Channel, threshold, prefix and ignored channels, server by server. Servers can also choose whether copies follow edits and deletions of the original.</sub></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-avisos.svg" width="44" alt=""><br><b>Author notice</b><br><sub>Direct message when their message enters the board. Turn it on or off with <code>/notify</code>; the dashboard can also limit it to new records.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-dashboard.svg" width="44" alt=""><br><b>Web dashboard</b><br><sub>Leaderboards, statistics, achievements and an on-this-day highlight. Server admins can also change settings.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-comandos.svg" width="44" alt=""><br><b>26 slash commands</b><br><sub>The full list is on <a href="https://skullboard.vercel.app/comandos">the website</a>.</sub></td>
  </tr>
</table>

Each server can turn on skull achievements: its own tiers, optional roles and a monthly top. `/perfil` and `/logros` show each member's progress.

The highlights database stores identifiers and skull counts. The dashboard can show a preview of the message from Discord. Details are in the [privacy policy](https://skullboard.vercel.app/privacy).

To support SkullBoard, use `/vote` in Discord or [vote on Top.gg](https://top.gg/bot/1367463352774955059/vote).

<img src="assets/screens/vote-es-en.png" alt="Demo of /vote in Spanish and English, with a button that opens Top.gg." width="100%">

Demo of the private `/vote` reply in Spanish and English.

## Dashboard

<img src="assets/screens/dashboard-duo.png" alt="Dashboard ranking and settings with demo data" width="100%">

Screenshots use demo data. Left: a server's ranking. Right: the settings page, visible to administrators only.

## Getting started

1. [Invite the bot](https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands) to your server.
2. Pick the highlights channel with `/set_channel`.
3. Set how many skulls are needed with `/set_min`. One is enough by default.

If you would rather not type commands, `/setup` opens a guided panel with menus and buttons: channel, ignored channels, minimum skulls, auto-pin, and what happens on edits and deletions.

That is all it needs. `/setup_pin`, `/ignore` and `/prefix` are optional, and everything can also be changed from the [dashboard](https://skullboard.vercel.app/dashboard).

A message from a private channel can appear on a public board if it gets enough skulls. Use `/ignore` or add the channel to **Ignored channels** in the dashboard to exclude it. Existing copies stay on the board.

## FAQ

<details>
<summary>Which permissions does the bot ask for?</summary>

View channels, send messages (including in threads), embed links, attach files, read message history and use application commands. Auto-pin also needs the ability to pin messages in the highlights channel.
</details>

<details>
<summary>Does it store my messages?</summary>

No. It stores server, channel, message and author identifiers, the skull count and the server's settings. The dashboard can retrieve text and an image from Discord for a temporary preview if you can read the channel’s history. More in the [privacy policy](https://skullboard.vercel.app/privacy).
</details>

<details>
<summary>How much does it cost?</summary>

It is free.
</details>

<details>
<summary>Where do I ask for help or suggest something?</summary>

Use the contact form on the [website](https://skullboard.vercel.app/#contacto).
</details>

## Milestones

<img src="assets/historia.svg" alt="Timeline of the project's milestones from May 2025 to December 2026" width="100%">

## What's new

- `v1.14` (20 Dec 2026): searchable command guide, board review progress and safer imports.
- `v1.13` (2 Dec 2026): `/vote`, prefix versions of every command, an on-this-day highlight and the month's podium in the dashboard.
- `v1.12` (8 Nov 2026): skull achievements with roles, `/perfil` and `/logros`, and the website in English and Spanish.
- `v1.11` (4 Nov 2026): per-server statistics in the dashboard, and `/setup` with a full walkthrough and quick settings.
- `v1.10` (31 Oct 2026): guided setup with `/setup`, edit and delete settings, and the bot moved to Frankfurt.
- `v1.9.2` (12 Sep 2026): redesigned website and dashboard, with search, filters and per-server settings drafts.
- `v1.9.1` (3 Sep 2026): live system status and a leaderboard with avatars and message links.

Every version is in the [changelog](CHANGELOG.md) (Spanish) and the [releases](https://github.com/ParedesYTecho/Skullboard/releases).

## Behind the bot

An event-driven bot looks simple until twenty people react to the same message within two seconds.

<img src="assets/arquitectura.svg" alt="Architecture: Discord, a Python process on Render running the bot and the Flask API, Supabase, and the web on Vercel" width="100%">

- Reaction bursts. Each message has a two-second timer that restarts with every reaction, plus a lock that prevents two checks from overlapping. Twenty reactions in a row produce one check.
- Discord rate limits. Bulk operations such as reconciling a whole board with `/resync` go through a global limiter of 8 requests per second for the whole process, so running them on several servers at once does not exhaust the bot's quota.
- Dashboard sessions. The browser gets an opaque session cookie. You can choose to keep it for up to 30 days on that device. Discord tokens are encrypted on the server and never reach the client. The OAuth `state` is stored as an HMAC and works only once.
- Closed-by-default database. Tables have row-level security with no public policies. Only the backend can read them.
- Testing. Static checks, authentication tests, and a local environment that runs the real backend with simulated Discord and database behind a proxy that mirrors production. A real browser walks through login, settings and logout.
- Dashboard queries. With a cold cache, the ranking fetches Discord profiles in parallel. The random highlight reads the original message and, if it cannot, uses its copy in the highlights channel.

The [technical case study](docs/technical-case-study.md) goes deeper into four concrete problems and how they were solved.

## Links

[Website](https://skullboard.vercel.app) · [Dashboard](https://skullboard.vercel.app/dashboard) · [Changelog](https://skullboard.vercel.app/cambios) · [Terms](https://skullboard.vercel.app/terms) · [Privacy](https://skullboard.vercel.app/privacy) · [Contact](https://skullboard.vercel.app/#contacto)

<p align="center">
  <sub>A project by GlobalFerociouS · © 2025–2026 SkullBoard. All rights reserved</sub>
</p>
