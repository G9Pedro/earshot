# Earshot

Hear the players around you. Proximity voice chat for [Marrow](https://github.com/MarrowMC/marrow) on Minecraft 26.4.1, written in Blood from the microphone to the codec.

![Someone talking, with a sign over their head](docs/talking.png)

- Voices come from where people stand, get quieter with distance and stop at the edge of their range.
- Whisper, talk or shout: 8, 32 or 80 blocks.
- Walls muffle voices, more with every block.
- Hold a key to talk, or let your voice open the microphone.
- Noise removal, automatic level, and a volume for each player.
- The microphone is really off while you are muted, deafened, alone, or on a server without Earshot.
- No extra port. Voice travels over the game's own connection, and the server only sends it to players who are in range.

## Install

Earshot needs a build of Marrow newer than 0.3.5. It uses `Audio.stream_spread`, which is waiting in [MarrowMC/marrow#270](https://github.com/MarrowMC/marrow/pull/270).

From this folder, with `MARROW_SDK` set to your Marrow checkout:

```sh
marrow fuse --compile . --mc 26.4.1 -o earshot.clot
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
```

## How it works

| File | Part |
| --- | --- |
| `talk.blood` | Microphone, noise removal, level, and when to send |
| `relay.blood` | The server: who is in range, and how much one player may send |
| `listen.blood` | Playback: one stream for each speaker, delay, gaps, distance and walls |
| `panel.blood`, `overhead.blood` | HUD, settings screen and the sign over people's heads |
| `murmur/` | The codec, a package of its own |

Murmur sends 47 frames of 21 ms each second, at most 88 bytes each, or about 33 kbit/s. No frame depends on another, so you can walk into range in the middle of a word.

Measured with a real server and two real clients on one machine, at about 30 fps: 102 to 111 ms from microphone to ear, without the sound card's own buffer.

## Limits

- Sound is handled once a frame. Below about 15 fps, or in a long freeze, voices get gaps.
- Voice shares the game's connection, so a stalled connection stalls voices too.
- It has been tested with recorded speech played into real clients on Linux. Real microphones and sound cards, Windows and macOS clients in a live game, and worlds open to LAN have not been tried yet.

## Work on it

```sh
marrow test . --sdk ../marrow
```

The codec's own tests need `murmur` inside a Blood workspace: `blood test murmur`.

## Credits

The codec's tables were tuned on speech from the [CSTR VCTK Corpus](https://datashare.ed.ac.uk/handle/10283/3443) by the University of Edinburgh, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

MIT license.