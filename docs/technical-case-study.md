# Technical case study: SkullBoard

[Back to the README](../README.en.md) · [Español](caso-tecnico.md)

SkullBoard counts skulls and copies messages. Next to the bot there is an API, a dashboard with Discord login, and a database holding third-party data, and each of those raises its own problems. This document covers the decisions that taught me the most. The code is private, so I describe the design without showing listings.

## Pieces and responsibilities

<img src="../assets/arquitectura-en.svg" alt="SkullBoard architecture" width="100%">

The bot and the API run in a single Python process deployed on Render. The bot uses `discord.py` with `AutoShardedBot` on top of the `asyncio` loop. The API is a Flask app served by Waitress in its own thread. It handles the dashboard (OAuth, per-server settings, rankings), the contact form and the system status. The website is static and served by Vercel, which rewrites `/api` to the backend, so the browser only ever talks to one origin. Data lives in PostgreSQL managed by Supabase.

A single process keeps deployment simple and lets bot and API share caches: when a setting is saved from the dashboard, the API invalidates the bot's cache. The cost is that both share resources, and a serious failure of the process hits both.

## 1. Twenty reactions on the same message

<img src="../assets/flujo-en.svg" alt="Flow of a reaction" width="100%">

The most direct approach would be to count and update on every reaction. In a burst that means dozens of requests to Discord and to the database to arrive at the same number.

The fix has three layers. Reaction events are handled in their *raw* form, so they arrive even when the message is not in `discord.py`'s cache. A debouncer groups each message's reactions: it waits two seconds and restarts the wait on every new reaction. The timer carries a generation number so that a stale timer cannot fire a check that no longer applies. Then a per-message lock guarantees that two checks of the same message never overlap.

The lock was the delicate part. A keyed lock that is never cleaned up holds memory forever, and one that is cleaned up badly can be released while another task is waiting on it. The implementation counts references and removes the lock when nobody uses it, even if the waiting task is cancelled.

The same idea applies to deletions. When messages are deleted in bulk, the bot groups queries in batches of up to a hundred identifiers and caps concurrent deletion tasks at eight, so it does not saturate database connections.

Each server's settings, prefix, ignored channels and record are kept in caches that expire after two to five minutes. They are invalidated explicitly on write, so a change made from the dashboard takes effect immediately.

## 2. When the board and reality disagree

<img src="../assets/resync-en.svg" alt="Steps of /resync: server lock, read the channel and group copies. If the original exists the count is fixed, if it was deleted the copy is removed when the server allows it, and if it cannot be checked nothing is touched" width="100%">

To fix counts and find duplicates, `/resync` groups copies by original message. If the history is incomplete, it leaves the copies alone. With a complete history, it checks the original and the stored reference before removing duplicates. It removes copies of a deleted original only when Discord confirms the deletion and the server has enabled that setting. It skips ignored channels.

That operation makes many Discord calls, and several servers may run it at once. So they all share a limiter of 8 requests per second, well below the API's global limit. A per-server lock also stops two reconciliations of the same channel from competing.

Partial failures are handled separately. If the database does not answer when the bot asks whether a message is already highlighted, the bot posts nothing and retries, because assuming it does not exist would create a duplicate. If Discord accepts the post but the database does not save the record, the bot removes the post it just published instead of leaving it orphaned. There are three retries, after 5, 20 and 60 seconds, and only for transient failures (database errors or Discord 5xx responses).

## 3. A dashboard with Discord login

The dashboard lets users browse rankings and, for administrators, change settings. It uses OAuth2 with Discord for that.

<img src="../assets/login-en.svg" alt="Login sequence: the API stores a single-use state bound to the browser with a temporary cookie, Discord returns a code, the API exchanges it for tokens and the browser receives a session cookie without tokens" width="100%">

### Discord tokens never reach the browser

After login the client gets an opaque cookie (`__Host-` in production, with `HttpOnly`, `Secure` and `SameSite=Lax`). By default the cookie lasts for the browser session. Selecting "Keep me signed in" lets it last up to 30 days. The server stores the tokens encrypted with Fernet, keyed by an HMAC of the session identifier. The first version kept sessions in process memory, which were lost on every restart and could not scale past one worker. Moving them to the database forced me to solve token renewal: two simultaneous requests could renew the same session. A conditional reservation on the row itself works as a distributed lock and removes that race. A later logout never recreates the session.

### The OAuth `state` works once, in one browser

It is random, expires after ten minutes and is consumed when Discord redirects back, so replaying the request fails. It is also bound to the browser that started the login: the API sets a temporary cookie with a second random value and stores only an HMAC of the two together. If someone opens the return link in another browser, that cookie is missing and the login is rejected.

This check went back and forth. I removed it in September 2026 so the browser would receive a single cookie, thinking a random, single-use `state` was enough. It is not: it proves the request came from the API, but not that the person coming back is the one who started. I restored it in `v1.14`.

### Discord returns more scopes than you ask for

If the user had previously authorised the application with other scopes, the response includes them. The first version compared scopes with exact equality and rejected those users with a confusing error. Now the required ones must be present, and casing is normalised.

### The backend does not trust the client on writes

Settings changes require a CSRF header, an allowed origin and administrator permissions checked against Discord. The chosen channel must be visible to the bot before it is saved, because accepting any numeric identifier would let someone point the board at a place it cannot write to.

## 4. A bug the tests could not see

A change that tightened headers and origin checks removed the exception for `GET /api/auth/start`, the one route that did not require an `Origin` header. All tests passed. But browsers do not send `Origin` on same-origin GET requests, and the dashboard calls that route exactly that way, through the Vercel proxy. In production, login would have returned 403 for everyone.

The tests missed it because they sent the header by hand. A review caught it before it reached production, and I confirmed it by building an environment that reproduces the whole path: the real backend, Discord and the database simulated in memory, a local proxy that forwards headers the way Vercel does, and a real Chrome browser. The fix accepts a GET without `Origin` only on that route and only when `Sec-Fetch-Site` does not indicate a cross-site request. The tests now check both sides: same-origin login works, and cross-site requests are rejected.

That environment stayed as part of the test suite. It covers login, session persistence, `state` replay, logout and saving settings.

## Data, security and the status page

Tables have row-level security enabled with no policies for public clients. Only the backend's service role has access. I did not add client policies while there was no reliable mapping between Supabase users and Discord server owners. The database holds identifiers, counters and configuration, not message text.

The status page only shows measured figures. When the bot's provider is not registered it answers `unknown`. It once displayed an uptime and an SLA that nothing was measuring, and I removed them; the 90-day history it shows now comes from UptimeRobot, an external monitoring service.

## Testing and deployment

There are three kinds of tests: static checks of project invariants, authentication and route tests with Flask's test client, and the end-to-end walkthrough in a real browser. Deployments come from the protected main branch through pull requests. Render redeploys the backend and Vercel the website, and each previous deployment stays available for rollback.

## Leaderboards and previews

Each leaderboard shows 25 entries and "Load more" adds 25 more, up to 100. The database always returns an ordered prefix with a stable tie-break, so extending the list never repeats or skips rows. With a cold cache, Discord profiles are requested in parallel.

The random highlight reads the original message and, if it cannot, uses the copy posted in the highlights channel. The dashboard tells a failed request apart from a server that has no highlights yet.
