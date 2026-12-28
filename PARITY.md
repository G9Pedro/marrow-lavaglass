# Parity with Lava Turns Sand into Glass

Upstream: [Mars-The-Planet/Lava-Turns-Sand-into-Glass](https://github.com/Mars-The-Planet/Lava-Turns-Sand-into-Glass),
branch `1.21.1`, commit `5a5020e`, version 2.3, MIT.

| Upstream | Here |
|---|---|
| A listed block placed beside or under lava becomes glass | The same, one tick later |
| A listed block placed into lava becomes glass | The same for a placed block |
| A listed block that falls and lands beside or under lava becomes glass | The same |
| A listed block that falls into a single block of lava, with no lava left above or beside it, becomes glass | Not done: it stays sand. The change feed does not say that lava was there before |
| A neighbour update beside lava turns the block | A change of the block or of one of its six neighbours does |
| Lava below does nothing | The same |
| Modded fluids in the `#minecraft:lava` fluid tag count | Not done: only Minecraft's lava counts |
| Every change is seen | A tick with more than about 4,000 block changes (a large `/fill`) can miss some |
| `blocks_to_glass`, read at start (Deimos config, in game) | `blocks_to_glass` as one line with commas, read again on a config reload |
| Needed on both sides | Needed on the server only |

## Better than the original

| What | Proof |
|---|---|
| A changed list works after a config reload. Upstream's README: "any changes will require restarting Minecraft" | test "the list of blocks follows the config after a reload" |
| Each block state is compared with the list once. Upstream's `isOnSandList` runs `ResourceLocation.parse` and a registry lookup per entry on every call | `kind` in `lib.blood`; a tick without changes allocates nothing (test) |