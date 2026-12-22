<p align="center">
  <img src="assets/banner-en.svg" alt="SkullBoard · Highlight the best of your chat" width="100%">
</p>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands"><b>Add to Discord</b></a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app/dashboard?demo=1">Try the demo</a>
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

SkullBoard is a Discord bot for communities that already use the 💀 reaction as applause. When a message collects enough skulls, the bot copies it into a separate channel, where the server's best messages pile up. It also keeps score: who has the most skulls, which messages got the most votes this month and this year, and what the record is.

<img src="assets/screens/destacado-en.png" alt="Example: a message by Maite in #memes with 6 skulls and the copy SkullBoard posts in #skullboard, with author, text, count and a link to the original" width="100%">

Each new skull updates that same copy, and the marker changes from 💀 to ☠️ when the minimum is doubled. If the author edits or deletes the message, the copy follows, unless the server prefers to keep it as it was.

The project started in May 2025. This repository explains what the bot does and how it is built; the source code is private.

## Getting started

1. [Add the bot](https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands) to your server.
2. Type `/setup`, then pick the highlights channel and how many skulls it takes.

The assistant works with menus and buttons. If you prefer commands, `/set_channel` and `/set_min` do the same, and you can change everything later from the [dashboard](https://skullboard.vercel.app/dashboard). You need to be a server administrator.

> [!IMPORTANT]
> A message from a private channel can end up on a public board if it gets enough skulls. To exclude that channel, use `/ignore` or add it to "Ignored channels" in the dashboard. Copies that already exist stay on the board.

## What it includes

<table>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-tablon.svg" width="44" alt=""><br><b>Automatic highlights</b><br><sub>Copies messages that reach the minimum, with up to 10 images. It can pin the most voted ones.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ranking.svg" width="44" alt=""><br><b>Leaderboards</b><br><sub>Most voted members and messages this month, this year or of all time.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ajustes.svg" width="44" alt=""><br><b>Per-server settings</b><br><sub>Channel, minimum, prefix, language, ignored channels, and what happens when the original is edited or deleted.</sub></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-avisos.svg" width="44" alt=""><br><b>Notices and achievements</b><br><sub>A direct message when something of yours is highlighted; turn it off with <code>/notify</code>. Each server can define achievements with roles and a monthly top.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-dashboard.svg" width="44" alt=""><br><b>Web dashboard</b><br><sub>Leaderboards, statistics and achievements with your Discord account. Administrators change the settings there.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-comandos.svg" width="44" alt=""><br><b>26 slash commands</b><br><sub>All of them also work with a prefix, like <code>sk!top</code>. See the <a href="https://skullboard.vercel.app/comandos">command guide</a>.</sub></td>
  </tr>
</table>

The website and the bot are available in English and Spanish. The bot uses the language each server chooses.

## Dashboard

The [demo](https://skullboard.vercel.app/dashboard?demo=1) opens without signing in and uses made-up data, the same as these screenshots.

<img src="assets/screens/panel-ranking-en.png" alt="Leaderboard of a demo server: an on-this-day highlight, the December podium and the three members with the most skulls" width="100%">

<img src="assets/screens/panel-estadisticas-en.png" alt="Statistics of the same server: last month's skulls and highlights, compared with the month before, and a twelve-month chart" width="100%">

## FAQ

<details>
<summary>Which permissions does the bot ask for?</summary>

View channels, send messages (including in threads), embed links, attach files, read message history, use application commands and manage roles. The last one is for handing out achievement roles; if you are not going to use them, you can take it away. It does not ask for administrator permissions.

To pin messages it also needs "Manage Messages" in the highlights channel. The invite does not include it: grant it only if you turn on automatic pinning.
</details>

<details>
<summary>Does it store my messages?</summary>

The database stores server, channel, message and author identifiers, the skull count and the settings. The text and images of highlights stay on Discord. The dashboard can ask Discord for them to show a preview, only if you can read the history of the source channel or the highlights channel, and keeps it in memory for ten minutes at most. The details are in the [privacy policy](https://skullboard.vercel.app/privacy).
</details>

<details>
<summary>How much does it cost?</summary>

It is free. If you want to help, use `/vote` in Discord or [vote on Top.gg](https://top.gg/bot/1367463352774955059/vote).
</details>

<details>
<summary>Where do I get help or report a problem?</summary>

Use the contact form on the [website](https://skullboard.vercel.app/#contacto). If the bot is not responding, check the [status page](https://skullboard.vercel.app/estado) first.
</details>

## How it is built

<img src="assets/arquitectura-en.svg" alt="Architecture: Discord, a Python process on Render running the bot and the Flask API, Supabase, and the website on Vercel" width="100%">

The bot and the API share one Python process on Render, the data lives in PostgreSQL (Supabase) and Vercel serves the website. These parts took the most work:

- Reaction bursts. If twenty people react to the same message within two seconds, the bot runs a single check. Each message has a timer that restarts with every reaction and a lock that keeps two checks from overlapping.
- Discord limits. `/resync` goes through a whole board. Every run in progress shares a limit of 8 requests per second, so they do not use up the bot's quota.
- Login. Discord tokens are encrypted on the server and never reach the browser, which only gets an opaque session cookie.
- Testing. A local environment runs the real backend with simulated Discord and database, and a browser walks through login, settings and logout.

The [technical case study](docs/technical-case-study.md) covers four of those problems and how they were solved.

## Milestones

<img src="assets/historia-en.svg" alt="Timeline of the project's milestones from May 2025 to December 2026" width="100%">

The latest version is `v1.14` (20 December 2026), with a searchable command guide, visible `/resync` progress and an import that stops if it cannot read the whole history. The [changelog on the website](https://skullboard.vercel.app/cambios) lists every version in English.

## Links

[Website](https://skullboard.vercel.app) · [Dashboard](https://skullboard.vercel.app/dashboard) · [Commands](https://skullboard.vercel.app/comandos) · [Status](https://skullboard.vercel.app/estado) · [Terms](https://skullboard.vercel.app/terms) · [Privacy](https://skullboard.vercel.app/privacy) · [Contact](https://skullboard.vercel.app/#contacto)

<p align="center">
  <sub>A project by GlobalFerociouS · © 2025-2026 SkullBoard. All rights reserved. Not affiliated with Discord Inc.</sub>
</p>
