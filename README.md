<p align="center">
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-home.jpeg" width="260" alt="Duelel home screen"></a>
  &nbsp;
  <a href="https://duelel.cyberhat.com.br"><img src="docs/screenshots/mobile-treino-concluido.jpeg" width="260" alt="Duelel practice results"></a>
</p>

<p align="center">
  <a href="https://duelel.cyberhat.com.br"><b>Jogar agora</b></a> · <a href="README.en.md">Read in English</a>
</p>

# Duelel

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

`READY_TIMEOUT_MS`, `CROSS_PLATFORM_AFTER_MS`, `RACE_MAX_MS`, `GRACE_MS`, `PRESENCE_THROTTLE_MS` e `DB_RETRY_MS` existem só pra acelerar os testes. Não configure em produção.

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
