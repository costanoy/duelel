<p align="center">
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-home.jpeg" width="260" alt="Duelel home screen"></a>
  &nbsp;
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-treino-concluido.jpeg" width="260" alt="Duelel practice results"></a>
</p>

<p align="center">
  <a href="https://duelel.cyberhat.com.br"><b>Jogar agora / Play now</b></a> · <a href="#duelel-português">Leia em português</a>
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

`READY_TIMEOUT_MS`, `CROSS_PLATFORM_AFTER_MS`, `RACE_MAX_MS`, `GRACE_MS` and `PRESENCE_THROTTLE_MS` only exist to speed up tests. Don't set them in production.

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

---

# Duelel (Português)

Corrida de digitação em tempo real. A ideia é simples: um jogo de digitação, mas competindo direto contra outra pessoa.

**No ar em:** https://duelel.cyberhat.com.br

Esse projeto nasceu em outubro de 2021, como o meu primeiro jogo para Web. Desses anos para cá, com tudo o que aprendi trabalhando como dev, decidi refazer o jogo do zero, colocando o meu conhecimento em prática e melhorando tudo o que era antes um site simples com um jogo de digitação.

## O que dá pra fazer no jogo

- Duelo online contra outra pessoa, via partida rápida (matchmaking automático) ou sala privada por link ou código de 5 letras, com revanche no fim
- Bot pra enfrentar quando a fila tá vazia (ele sempre se apresenta como bot, e o nível se ajusta ao seu)
- Treino sozinho: 30 segundos, 26 palavras ou o Texto Duelel fixo, com recorde pessoal por modo e um fantasma do seu recorde pra correr contra
- Desafio do dia: o mesmo texto de 30 segundos pra todo mundo naquele dia (por idioma, pela data do aparelho)
- Compartilhar o resultado como link de desafio: o amigo corre contra o seu fantasma no mesmo texto, sem precisar estar online junto
- Gráfico de ritmo, letras que você mais erra e sequência de dias, tudo salvo no aparelho
- Ranking com melhores PPM em abas (geral / Texto Duelel × teclado / celular), mostrando a sua posição mesmo fora do top 25
- Interface em PT-BR (`/`) e EN (`/en`), com a escolha salva no aparelho
- Instalável como PWA (depois da 1ª visita abre offline: treino, desafio do dia, bot e links de desafio) e empacotado pra Google Play (ainda em fase de testes antes de ser lançado)

## Stack

**Front-end:** HTML/CSS/JS puro. Queria ver até onde dava pra levar sem React/Vue, e no fim ajudou a manter o app leve e rápido de carregar.

**Back-end:** Node.js com o módulo `http` nativo servindo os arquivos estáticos, `ws` cuidando do WebSocket (matchmaking, salas, sincronização da corrida em tempo real) e `pg` guardando o ranking num banco Postgres (Supabase).

**Deploy:** Render, com deploy automático a cada push no GitHub. O ranking mora no Postgres do Supabase (via a variável `DATABASE_URL`), então sobrevive a redeploys e restarts independente do plano do Render.

## Como funciona o multiplayer

- Ao entrar na fila, o servidor te pareia com quem está na mesma plataforma e idioma. Depois de 15 s esperando, teclado e celular do mesmo idioma se enfrentam. O idioma nunca cruza (o texto depende dele).
- Só quando os dois confirmam é que o servidor sorteia o horário de largada e manda o texto pros dois ao mesmo tempo. Cada tecla digitada é retransmitida pro adversário via WebSocket, e o próprio servidor decide o vencedor (por tempo de conclusão) evitando que o cliente minta sobre o resultado. Se ninguém terminar em 2 minutos, vence quem foi mais longe.

## Rodando local

```bash
npm install
npm start
```

Abre em `http://localhost:8080`. Pra testar um duelo, abra duas abas (ou dois dispositivos na mesma rede).

Sem a variável `DATABASE_URL` apontando pra um banco Postgres, o servidor sobe do mesmo jeito, só o ranking fica desativado, o resto funciona normal.

## Variáveis de ambiente

- `DATABASE_URL`: connection string do Postgres. Obrigatória pro ranking.
- `PG_CA_CERT` (opcional): o certificado da CA do banco (PEM, com as quebras de linha), pra o TLS ser verificado de verdade. Se usar, não coloque `sslmode` na `DATABASE_URL`, senão ele passa por cima dessa configuração.
- `PORT`: porta HTTP (padrão 8080; o Render define sozinho).

`READY_TIMEOUT_MS`, `CROSS_PLATFORM_AFTER_MS`, `RACE_MAX_MS`, `GRACE_MS` e `PRESENCE_THROTTLE_MS` existem só pra acelerar os testes. Não configure em produção.

## Estrutura

```
server.js                  server (http + websocket + postgres)
package.json
render.yaml                 blueprint de deploy do Render
public/
  index.html                o app inteiro — front-end, sem build step
  manifest.webmanifest      PWA
  sw.js                     service worker (cache offline, pro app abrir sem internet)
  icons/                    ícones do app
  privacidade.html          política de privacidade (PT)
  privacy.html              política de privacidade (EN)
Caddyfile, deploy/          configs de referência (nginx, systemd) pra quem for hospedar em VPS próprio
```
