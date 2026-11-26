<p align="center">
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-home.jpeg" width="260" alt="Duelel home screen"></a>
  &nbsp;
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-treino-concluido.jpeg" width="260" alt="Duelel practice results"></a>
</p>

<p align="center">
  <a href="https://duelel.cyberhat.com.br"><b>Jogar agora / Play now</b></a> · <a href="README.md">Leia em português</a>
</p>

# Duelel

Real-time typing race. Simple idea: a typing game, but racing directly against another person.

**Live at:** https://duelel.cyberhat.com.br

This project started back in October 2021, as my first web game. Since then, with everything I've learned working as a dev, I decided to rebuild it from scratch — putting that knowledge into practice and improving on what used to be a simple site with a typing game.

## What you can do

- Online duel against another person, either through quick match (automatic matchmaking) or a private room via link or 5-letter code, with rematch at the end
- A bot opponent when the queue is empty (it always says it's a bot, and its level adapts to yours)
- Solo practice: 30 seconds, 26 words, or the fixed Duelel Text, with a personal best per mode and a ghost of your record to race against
- Daily challenge: the same 30-second text for everyone that day (per language, by the device's local date)
- Share your result as a challenge link: your friend races your ghost on the same text, no need to be online at the same time
- Pace chart, most-missed letters and a day streak, all saved on the device
- Leaderboard with best WPM in tabs (overall / Duelel Text × keyboard / mobile), showing your position even outside the top 25
- Interface in PT-BR (`/`) and EN (`/en`), with the choice remembered on the device
- Installable as a PWA (after the first visit it opens offline: practice, daily challenge, bot and challenge links) and packaged for Google Play (still in closed testing before release)

## Stack

**Front-end:** plain HTML/CSS/JS. Wanted to see how far I could take it without React/Vue, and it ended up keeping the app light and fast to load.

**Back-end:** Node.js with the native `http` module serving static files, `ws` handling the WebSocket side (matchmaking, rooms, real-time race sync), and `pg` storing the leaderboard in a Postgres database (Supabase).

**Deploy:** Render, auto-deploying on every push to GitHub. The leaderboard lives in Supabase's Postgres (via the `DATABASE_URL` env var), so it survives redeploys and restarts regardless of Render's plan.

## How the multiplayer works

- When you join the queue, the server pairs you with players on the same platform and language. After 15 s waiting, keyboard and phone players of the same language are paired with each other. Language never crosses (the text depends on it).
- The countdown only starts once both players confirm ready — the server then rolls the start time and sends the text to both at once. Every keystroke gets relayed to the opponent over WebSocket, and the server itself decides the winner (by completion time), so the client can't lie about the result. If nobody finishes within 2 minutes, whoever got further wins.

## Running locally

```bash
npm install
npm start
```

Opens at `http://localhost:8080`. To test a duel, open two tabs (or two devices on the same network).

Without a `DATABASE_URL` env var pointing to a Postgres database, the server still starts — the leaderboard just gets disabled, everything else works normally.

## Environment variables

- `DATABASE_URL`: Postgres connection string. Required for the leaderboard.
- `PG_CA_CERT` (optional): the database CA certificate (PEM, with its line breaks), so TLS is actually verified. When you use it, don't put `sslmode` in `DATABASE_URL`, or it overrides this setting.
- `PORT`: HTTP port (default 8080; Render sets it on its own).

`READY_TIMEOUT_MS`, `CROSS_PLATFORM_AFTER_MS`, `RACE_MAX_MS`, `GRACE_MS`, `PRESENCE_THROTTLE_MS` and `DB_RETRY_MS` only exist to speed up tests. Don't set them in production.

## Structure

```
server.js                  server (http + websocket + postgres)
package.json
render.yaml                 Render deploy blueprint
public/
  index.html                the whole app — front-end, no build step
  manifest.webmanifest      PWA
  sw.js                     service worker (offline cache, so the app opens without internet)
  icons/                    app icons
  privacidade.html          privacy policy (PT)
  privacy.html              privacy policy (EN)
Caddyfile, deploy/          reference configs (nginx, systemd) for anyone self-hosting on a VPS
```
