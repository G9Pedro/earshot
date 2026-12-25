# Earshot for mod makers

Give a creature a voice, turn a player into a demon, let a painting repeat what was said in front of it, or put a whisper into one head and no other.

Copy [`api.blood`](../api.blood) into your mod and put your own namespace in it. That is all. Your mod does not depend on Earshot: without it every call does nothing, and `Earshot.here()` says so.

Everything happens in the server's half of your mod. Players need Earshot, not your mod, to hear the result.

## Speak

```blood
// A cow with an opinion. 48 kHz mono, from a file or from text to speech.
Earshot.say(1u32, VoiceSpot.of(cow.bits), VoiceTone.plain(), pcm)

// The last thing this player said, lower, from the well.
let deep: VoiceTone = VoiceTone.plain()
deep.semitones = -7.0f32
Earshot.repeat(player, VoiceSpot.at(0i32, well), deep)

// Only this player hears it, wherever they go.
Earshot.play("diary", VoiceSpot.mind(player), VoiceTone.plain())
```

`say` returns how many milliseconds are left to say. Call it again with the same number before they run out and the speech goes on without a gap, so sound can be handed over while it is still being made.

`keep` saves the last thing a player said under a name, and `play` says it. Echo shards use the same names: what you keep as `diary` is in every shard called `diary`, and the other way round.

## Change voices

```blood
let demon: VoiceSpell = VoiceSpell.none()
demon.semitones = -9.0f32
demon.look = VOICE_HOLLOW
demon.carry = 2.0f32
Earshot.enchant(player, demon, 30.0f32)
```

`mute` silences them for everyone around. `line` joins everyone with the same number, at any distance and in any dimension: telepathy, a team channel, a phone. With both, only the line hears them.

A spell ends by itself, so nothing is left behind when your mod stops. To keep one up, cast it again before it ends. Spells of several mods add up, and casting your own again replaces it.

## Listen

Set `has_services: true` in your `marrow.blood`, ask for events once, and they arrive in your `on_service_call`. This is a whole mod: armor stands that mutter back what is said near them.

```blood
namespace statues

/// Who said something since the last tick.
pub struct State { priv spoke: Vec<u32> }

/// Asks Earshot for news.
pub fn on_init() needs { marrow.Core } { let _: bool = Earshot.listen(true) }

/// Earshot is busy while it calls, so this only takes a note.
pub fn on_service_call(_slot: u32, _caps: u64, hash: u64, op: u16, req: [u8]) -> Vec<u8> needs { marrow.Core } {
    if Earshot.event(hash, op, req) is .Some(e) && e.moment == .Said {
        if marrow.state_claim<State>(|| State { spoke: Vec.new<u32>() }) is .Some(lease) {
            lease.value.spoke.push(e.player)
            marrow.state_release<State>(move lease)
        }
    }
    Vec.new<u8>()
}

/// Lets the statues answer.
pub fn on_server_tick() needs { marrow.Core, marrow.WorldRead } {
    let .Some(lease) = marrow.state_claim<State>(|| State { spoke: Vec.new<u32>() }) else { return }
    let spoke: Vec<u32> = std.mem.replace<Vec<u32>>(mut lease.value.spoke, Vec.new<u32>())
    marrow.state_release<State>(move lease)
    let stone: VoiceTone = VoiceTone { semitones: -7.0f32, reach: 16.0f32, look: VOICE_HOLLOW }
    for player in spoke {
        let p: marrow.Vec3d = marrow.WorldRead.player_pos(player)
        let from: marrow.Vec3d = marrow.Vec3d { x: p.x - 8.0f64, y: p.y - 8.0f64, z: p.z - 8.0f64 }
        let to: marrow.Vec3d = marrow.Vec3d { x: p.x + 8.0f64, y: p.y + 8.0f64, z: p.z + 8.0f64 }
        let near: [ai.EntityId; 64] = [ai.ENTITY_NULL; 64]
        let n: u32 = marrow.WorldRead.entity_query_box(marrow.WorldRead.player_dim(player), from, to, mut near)
        for i in 0u64..n.to_u64() {
            let .Some(e) = marrow.WorldRead.entity_get(near[i]) else { continue }
            if e.type_hash == marrow.service_hash("minecraft:armor_stand") {
                let _: bool = Earshot.repeat(player, VoiceSpot.of(near[i].bits), stone)
            }
        }
    }
}
```

`Began` and `Ended` come at once, and `Said` when there is something to repeat: at the end of a sentence, or every four seconds of a long speech.

## Whose voice it is

Players decide, and Earshot holds you to it.

- `repeat` and `keep` are refused for players who turned off **Creatures and shards may repeat me**.
- `samples` returns the sound itself, 16 kHz mono as speech recognition likes it. It is empty unless the player turned on **Mods may listen to me**. That is off for everyone at first, so tell your players why you ask. If the sound leaves the server, tell them that too.
- Spectators are never reported.

## Limits

| | |
| --- | --- |
| Voices made with `say` at once, all mods together | 8 |
| Sound waiting in one of them | 30 seconds |
| Everything being repeated or said at once | 24 |
| Names kept in a world, shards included | 64, the oldest goes first |
| Longest spell | 1 hour |

The service is called `earshot.v1` and keeps its shape. If that ever has to change there will be an `earshot.v2` next to it.
