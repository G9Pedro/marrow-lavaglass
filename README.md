# Lava Turns Sand into Glass (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Lava Turns Sand into Glass in the game](./docs/cover.webp)
<!-- /pictures -->

Sand that touches lava turns into glass. For Minecraft `26.4.1` with
[Marrow](https://marrowmc.com), written in Blood.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Mars-The-Planet/Lava-Turns-Sand-into-Glass](https://github.com/Mars-The-Planet/Lava-Turns-Sand-into-Glass)
> (commit `5a5020e`, version 2.3, MIT) by Mars. It is not made by, endorsed by, or affiliated with
> the upstream author or Mojang Studios. It was written new in Blood after the behaviour of the
> upstream mod.

## What it does

Sand and red sand turn into glass when lava is above them or beside them: when you place them,
when they fall there, and when lava flows to them. Lava below does nothing.
Sand that the world generated beside lava changes once a block next to it changes.

## Who needs it

Only the server. Players need nothing.

## Settings

In the settings screen of the mod list in singleplayer, and in `config/lavaglass.bcfg` on a
dedicated server.

| Option | Default | What |
|---|---|---|
| `blocks_to_glass` | `minecraft:sand,minecraft:red_sand` | The blocks lava turns into glass, with a comma between them. Up to 64 |

## Better than the original

- **A new list works at once.** The original asks for a restart after the list is changed.
- **The list is not parsed again and again.** The original parses every entry of the list each
  time it looks at a block. Here each block state is looked up once.

## Install

In the Marrow launcher, or `marrow add lavaglass`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/lavaglass.json`](./tests/e2e/lavaglass.json), passes in the real Minecraft 26.4.1.

## License

Port code: MIT ([`LICENSE`](./LICENSE)). Upstream: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM)).
