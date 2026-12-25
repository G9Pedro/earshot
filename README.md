# Earshot

Hear the players around you. Proximity voice chat for [Marrow](https://github.com/MarrowMC/marrow) on Minecraft 26.4.1, written in Blood from the microphone to the codec.

![Someone talking, with a sign over their head](docs/talking.png)

- Voices come from where people stand, get quieter with distance and stop at the edge of their range.
- Whisper, talk or shout: 8, 32 or 80 blocks.
- Walls muffle voices, more with every block.
- Hold a key to talk, or let your voice open the microphone.
- Noise removal, automatic level, and a volume for each player.
- The microphone is really off while you are muted, deafened, or on a server without Earshot. If the server turns creatures off, it is off while you are alone too.
- No extra port. Voice travels over the game's own connection, and the server only sends it to players who are in range.

## The world hears you too

- **Monsters come to your voice.** Talk and those within 12 blocks walk over to look. Shout and it is 40. A whisper is safe.
- **Sculk and wardens feel it.** A calibrated sensor set to 4 hears talking and one set to 15 hears only shouting, so a door can open when you yell at it.
- **Animals run from shouts.** Herd your cows by screaming at them.
- **Yell for real** and it carries like a shout. Earshot learns how loud you normally are.
- **Parrots repeat you**, higher and a little later. **Villagers hum it back** with their mouths shut: your melody, none of the words.
- **Something in the dark sounds like your friend.** Every now and then, a monster you cannot see says something a friend said earlier. The HUD shows their name. There is no sign over its head.
- **Last words.** Die in the middle of a sentence and it stops there. A moment later everyone hears how it ended.
- **Places remember.** For a day of the game, whoever walks past the spot hears it again. Mind what you shout when you go back for your things.

![The Fun tab of the settings](docs/fun.png)

## Gadgets

| Hold this | And you get |
| --- | --- |
| Lightning rod | A radio. Everyone with a rod in the hotbar or off hand hears you, at any distance and in any dimension. Rename it in an anvil to pick a channel. Thunder makes it crackle. |
| Goat horn | A megaphone that carries three times as far. It wakes everything up. |
| Echo shard | A recorder. Hold it and talk, up to ten seconds, then sneak and it says it in your voice. |
| Carved pumpkin or a mob head, worn | A hollow voice |

The name of an echo shard says which recording is in it. Rename two to `diary` and they hold the same one, so you can leave a message in a chest, or send half of a pair to a friend. So can anyone who guesses the name. To monsters and sculk a shard is someone talking: use one as a decoy, or as the key to a door with a calibrated sculk sensor. A shard without a name is your own.

![An echo shard that has just heard something](docs/shard.png)

Slow falling and levitation make you squeak, speed a little less, and slowness makes you drawl. Small players sound small and giants rumble. Voices gurgle under water, and caves echo.

## Your voice, and who keeps it

For creatures and last words, the server keeps up to six recent sentences of each player, four seconds at most. They stay in memory, are never written to disk, and are gone when you leave.

Echo shards are different, since you talk into them on purpose: what they keep is saved with the world and stays when you leave. A world keeps the 64 latest.

Turn off **Creatures and shards may repeat me** in the settings and the server keeps nothing more of yours, not even in shards. A shard that already has your voice keeps it until someone talks over it.

Mods on the server never get the sound of your voice unless you turn on **Mods may listen to me**. It is off at first.

## Make something with it

Other mods can speak, change voices and listen through Earshot. See [Earshot for mod makers](docs/mods.md).

## Install

Earshot needs [Marrow 0.3.7](https://github.com/MarrowMC/marrow/releases) or newer.

To build it, unpack `marrow-sdk` from the same release, then run this in the Earshot folder:

```sh
marrow fuse --compile . --mc 26.4.1 --sdk ../marrow-sdk -o earshot.clot
```

Every player and the server need the same `earshot.clot`. On a dedicated server:

```sh
java -javaagent:marrow-agent-core.jar --enable-native-access=ALL-UNNAMED \
  -Dmarrow.server=true -Dmarrow.mc=26.4.1 -Dmarrow.dll=libmarrow.so -Dmarrow.clot=earshot.clot \
  -jar server.jar nogui
```

## Keys

| Key | What it does |
| --- | --- |
| V | Talk while held |
| M | Mute your microphone |
| N | Silence everyone |
| B | Step between normal, shout and whisper |
| J | Settings |

All of them can be changed in the settings.

![The settings screen](docs/settings.png)

## Server settings

In `config/earshot.bcfg` on the server, in blocks:

```
range.whisper = "8"
range.normal = "32"
range.shout = "80"

fun.creatures = "on"
fun.parrots = "on"
fun.mimics = "8"
fun.last_words = "on"
fun.gadgets = "on"
fun.voices = "on"
```

`fun.mimics` is how many minutes pass between talking monsters for each player, on average. `0` turns them off. `fun.creatures` covers monsters, animals and sculk, `fun.parrots` villagers too, `fun.last_words` the places that remember them, `fun.gadgets` radios, megaphones and echo shards, and `fun.voices` size, potions, water and pumpkins.

## How it works

| File | Part |
| --- | --- |
| `talk.blood` | Microphone, noise removal, level, and when to send |
| `relay.blood` | The server: who is in range, and how much one player may send |
| `looks.blood` | How each player sounds right now, and what they talk through |
| `wild.blood` | Parrots and villagers, monsters with borrowed voices, and last words |
| `shards.blood` | What echo shards keep |
| `api.blood`, `mods.blood` | What other mods can ask for: their half and ours |
| `listen.blood` | Playback: one stream for each speaker, delay, gaps, distance and walls |
| `panel.blood`, `overhead.blood` | HUD, settings screen and the sign over people's heads |
| `murmur/` | The codec and the voice effects, a package of its own |

Murmur sends 47 frames of 21 ms each second, at most 88 bytes each, or about 33 kbit/s. No frame depends on another, so you can walk into range in the middle of a word.

Measured with a real server and two real clients on one machine, at about 30 fps: 102 to 111 ms from microphone to ear, without the sound card's own buffer.

## Limits

- Sound is handled once a frame. Below about 15 fps, or in a long freeze, voices get gaps.
- Voice shares the game's connection, so a stalled connection stalls voices too.
- Yelling, echoing caves and thunder on the radio have automated tests or are untried in a live game.
- It has been tested with recorded speech played into real clients on Linux. Real microphones and sound cards, Windows and macOS clients in a live game, and worlds open to LAN have not been tried yet.

## Work on it

```sh
marrow test . --sdk ../marrow-sdk
```

The codec's own tests need `murmur` inside a Blood workspace: `blood test murmur`.

## Credits

The codec's tables were tuned on speech from the [CSTR VCTK Corpus](https://datashare.ed.ac.uk/handle/10283/3443) by the University of Edinburgh, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

MIT license.