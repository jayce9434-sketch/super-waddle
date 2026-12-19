# ВОРМ (Vorm)

A Gorilla Tag style VR horror game that runs in the browser. VR only. Milestone 1: rig + movement, and the Big Grassland map.

## Put it on GitHub Pages
1. Make a new repository and upload every file from this zip to the top level (no folders needed).
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. Open `https://YOUR-NAME.github.io/REPO-NAME/` in the Meta Quest browser. It shows a black screen with a tree while it loads, then drops you into VR. If the browser wants a press first, pull the trigger anywhere on the black screen.

## Files
- `index.html` - the loading screen (black, one tree)
- `main.js` - loading, getting into VR, the game loop
- `loco.js` - Gorilla Tag movement (hands stick, body moves, fling to jump)
- `rig.js` - poses your rig: head, two-bone arms, hands, finger triggers
- `glb.js` - reads `Vorm_Rig.glb` (swap in a new rig with the same bone names)
- `world.js` - the Big Grassland and its collision
- `gfx.js`, `scene.js`, `tex.js` - the renderer and the washed-out Kord look: every level texture is ruined on purpose (half resolution so it stretches, smeared, grime streaks, dark blots, drained colour), and in the shader the textures stretch and wobble across the world with dark stains and drips crawling over everything
- `net.js` - multiplayer and voice chat, `audio.js` - sounds, `ui.js` - the in-VR settings panel
- `computer.js` - the computer by spawn (join rooms, change name, colour, mic on/off) and the badge board
- `vents.js` - Level 2: the vent maze, its dreidels and doors
- `poolrooms.js` - Level 3: the Poolrooms, plus the valve, bucket and fish models
- `poolgame.js` - Level 3 gameplay: valves, fish, the bucket, pikes
- `monsters.js` - Blood and Siphus
- `mimic.js` - the Mimic: disguise, brain, chase, its true form
- `ears.js` - microphone: when you talk, and what you say
- `lines.js` - the Mimic's voicelines (add a row here for each new .mp3). Newest: "No problem" (when you thank it), "I'm right here" (you ask where it is and it's close), "What's your name?" (it asks, and is pleased when you answer), "Wait, what?", "Follow me" (now and then it leads you somewhere, waits and calls "Over here!" if you fall behind), "Let's go", "Nice!" (dreidels, valves, fish), "Where's the last one?" (one left), "Did you hear that?" / "What was that?" (Blood's scream, Siphus' footsteps, the black screen, the grey event), "Don't touch that thing" (a Siphus close by), "I don't like it here" (vents and Poolrooms), "Stop looking at me" (when you stare), "You sound different today" (a rare slip) and "It's my turn to be you" (sometimes, right before it shows what it is)
- `Mimic.glb` + the `.mp3` files - the Mimic's true form, its voice, and the game's sounds
- `Blood.glb`, `Siphus.glb` - Blood and Siphus (both rigged; they have no animations, the game animates them)
- `rig_data.js`, `mimic_data.js`, `blood_data.js`, `siphus_data.js` - backup copies of the models, used only if a .glb can't load

## Movement and height
When you enter VR, stand up straight for 2 seconds: the game reads your real floor and your eye height, then sets you up so your hands reach the ground the way they do in Gorilla Tag. You stand a little lower than before and arms are longer by default, so the ground is easy to reach. Your visible arms stretch to wherever your hand really is, so the hand you see is always exactly where it touches things. Re-measure any time from the settings panel (click the **left stick**). Height, turning, hand angle, arm length and volume are there too.

## Multiplayer and voice chat
Up to 10 players per room. Everyone starts in room VORM. To change room, use the **computer** next to spawn (or add a code to the end of the link, like `.../REPO-NAME/#bobsroom`).

How players connect:
1. Everyone in a room meets on two free public relay servers at once (EMQX and HiveMQ, secure WebSocket). Movement always gets through the relay, even on networks that block direct connections.
2. Through the relay, every pair of players opens a direct WebRTC link: faster movement and **voice chat**. Voices come from each player's head and get quieter with distance; you can't hear someone who is on the other level.
3. If neither relay can be reached, it falls back to the free PeerJS cloud server.

The computer screen shows what is happening: how many players, and how many are connected directly or through the relay. Voice chat needs the GitHub version (the Claude test page blocks the microphone and direct links). No Claude login is needed on the GitHub version.

## The computer
A desk with a monitor and keyboard just left of spawn, Gorilla Tag style. Lift your hand over the keyboard and press a key down.
- **ROOM**, then type a code and press **ENTER** to join that room.
- **NAME**, then type a name and press **ENTER**.
- **COLOR**, then press **R**, **G** or **B** and a number **0-9** for how much of it. Everyone sees your new colour straight away (9 9 9 is the rig's own colours). The Mimic copies the colour of whoever it pretends to be.
- **MIC** turns your voice chat microphone on or off (the Mimic can still hear you either way).
- **DEL** deletes a letter.

## The Mimic
**It remembers you.** Everything you say to it is remembered, between its appearances too, and it builds trust in each player: thanking it, compliments, saying hi, saying sorry, laughing and walking together build trust; insults, accusations, telling it to leave, running from it and staring at it lose trust. Ask it the same thing twice and it knows you already asked. It only asks your name once. Accuse it often enough over time and it stops pretending. Trust changes everything: it follows and leads people it trusts, refuses orders from people it doesn't, waits longer before revealing itself when people are nice to it, and when it does reveal itself it goes for the person it trusts least. **It lies, rarely** (more to people it doesn't trust): asked "did you hear that?" it might say no when it did; asked where the door, the dreidels or the valves are, it says "follow me" and sometimes leads you the wrong way, somewhere far and empty, and if you followed it out there alone that's when it strikes.

**Can it understand you?** When it starts understanding words, "THE MIMIC UNDERSTANDS WORDS NOW" appears in front of you, and the first few things it understands show up as "HEARD: ...". The game always downloads its own speech recognition in the background (Whisper, about 40 MB, the first time; needs internet) because the Quest browser's own one usually hears nothing; until it's ready the Mimic can only go by your tone of voice. You can also look at the bottom line of the computer screen: it shows what the Mimic can hear on your headset ("EARS: UNDERSTANDS WORDS", "LEARNING WORDS 40%" while it downloads, or "VOICE ONLY") and "HEARD: ..." with the last words it understood. If the Quest browser's own speech recognition turns out not to work (it often hears nothing), the game notices after two tries and downloads its own (Whisper, about 40 MB, once); until that's done the Mimic can only go by your tone of voice.
How it moves: like a Gorilla Tag player, one hand drags back along the ground while the other swings round through the air and lands in front, so it moves in one continuous flow instead of stop-start; every stroke is a different length, height and speed, the rhythm drifts, and running turns into flings with air time. Its arms and head move on springs, so every motion speeds up and slows down like a real arm or neck instead of snapping, and while walking it mostly looks ahead with glances to the side. Newest behaviour: it looks where you are looking if you stare at something (and sometimes asks "what is that?" pointing there), waves back when you wave at it, backs off if you get right in its face, looks away for a moment when it starts talking like people do, answers after a different pause every time, and its head and hands are never perfectly still (it breathes, its controllers shake a little).
Every 200-280 seconds a vorm walks in that looks like a player and wears a player's name (alone, it wears yours). It moves with the same Gorilla Tag physics as you, looks at whoever is talking, waits until you finish and answers with its voicelines. Sometimes it says something that makes no sense: that is how you can tell.

It moves like a real Gorilla Tag player, not a bot: every arm stroke is a bit different, it pushes in bursts and glides, leans into it, shuffles around its play space, fidgets when it stands (scratching, clapping, drumming, looking at its hand, little hops), snap-turns or smooth-turns, and its eyes jump between you, the path ahead and what is around it instead of locking on.

**Walk with it:** set off walking and it walks beside you at your pace (behind you in the narrow vents), keeps the conversation going, points things out ("what is that?" at a real tree, the door, the computer), and stops and turns to you when you stop. You don't need to look at it to talk to it on a walk.

**It notices what you do:** running away ("why are you running?" / "wait for me", then it runs after you and asks "why?" or "what did I do?" when it catches up), walking off while it is talking to you, rushing at it, big jumps (sometimes it jumps too), climbing a tree, and hiding (it goes looking: "where are you?").

It works out whether you are talking to it: its name, whether you are looking at it, how close you are, whether you are already talking with it, and whether you are actually looking at and talking with someone else. It answers like a person (quick to hellos, a moment's thought for questions), nods while you talk, faces you, waves, points, shrugs, shakes its head, flinches when hit, sometimes stops mid-sentence when you talk over it, and reacts to the black screen, the grey event and dreidels.

When it drops the disguise it is unescapable on purpose: always far faster than you, it climbs trees after you and reaches round trunks. It drops the disguise and hunts when someone is disrespectful (swears, slurs, threats, harassment; two milder insults also count), when it gets the right moment (someone alone, close, looking away and not talking to it), when it is found out, or at 120 seconds if nobody is doing anything with it (talking or walking with it buys time, up to 300 seconds). When it catches someone it vanishes until the next spawn.

**Microphone:** the game asks for it on the black loading screen. Allow it so the Mimic can hear you. To understand your words on Quest, it downloads a small speech model once (about 40 MB from jsdelivr/Hugging Face). The settings panel (left stick) shows what it can do on the "Mic:" line. If that download is blocked it still holds a conversation from *how* you talk (how long, and whether your voice goes up at the end like a question), but it cannot hear swears that way. Loudness alone never counts as rude. Your words never leave your headset; other players only get what they meant (greeting, insult...).

**If the word download is blocked on your network** you can host the speech model with the game (this one part needs folders):
- `whisper/transformers.min.js` and the `ort-wasm*.wasm` files from the `dist` folder of `@xenova/transformers@2.17.2`
- `whisper/models/Xenova/whisper-tiny.en/` with `config.json`, `generation_config.json`, `preprocessor_config.json`, `tokenizer.json`, `tokenizer_config.json` and `onnx/encoder_model_quantized.onnx`, `onnx/decoder_model_merged_quantized.onnx` from huggingface.co/Xenova/whisper-tiny.en
The game tries that copy first.

**Voicelines:** 40 of them. It keeps a conversation going: it remembers what it just said and answers what you say back ("so guess what" → you: "what?" → a joke line; "wanna hop on gilla...?" → yes or no). While hunting you it talks in its real voice: slowed down and rough.

**Adding voicelines:** put the .mp3 next to `index.html` and add a row to `lines.js` with tags saying when it fits (and `expect` if it asks something).

## Sounds
Only these recorded sounds are used, nothing is generated:
- `Grasslands_Ambience.mp3` - the field (2x louder than recorded in the field, 3x in the vents; copies overlap so it never cuts out)
- `Grass_Hit_Sound.mp3` - your hands hitting the ground in the field
- `wood_hit_sound.mp3` - your hands hitting anything wooden: trees (trunk, branches and leaves), logs, the door, the desk, signs, the badge board. Bushes sound like grass.
- `poolrooms_hit_sound.mp3` - concrete: your hands hitting anything in the Poolrooms, and rocks in the field
- `splash.mp3` - your hands or head going into a pool, a fish dropped into the water or into the bucket
- `valve_turn.mp3` - every quarter turn of a valve (heard from the valve, also when someone else turns it), slower when it's done
- `keyboard_key_tap.mp3` - each key you press on the computer
- `Mimic_Untransform_Intentionally_Loud.mp3` - the disguise coming off: just as loud however far away you are, from its direction. Blood screams with it while it rushes at you.
- `plastic_hit_sound.mp3` - your hands hitting the computer monitor or the bucket
- `glass_hit_sound.mp3` - your hands hitting the computer screen or a ceiling light (vents and Poolrooms)
- `Mimic_Footstep_ONLY_when_unmimiced.mp3` - its footsteps, only in its true form (Blood and Siphus use it too)
- `Level_2_hit_sound.mp3` - metal: your hands hitting anything in the vents
- `spin_dreidel_.mp3` - a dreidel being spun (heard from where it is)
- `Open_Door.mp3` - going through a door
- `RepeatBlackscreenAudio.mp3` - repeats while the screen is black
- `everyone_looks_at_you_event.mp3` - the grey event
- `death_sound.mp3` - dying (`Major_Part_Comes_off.mp3` is no longer used)
Hit sounds (and the splash, key, valve and footstep) have the silence at the start of the file cut off when the game loads, so they play the instant your hand touches something, and they are evened out to the same loudness. To swap one, replace the file with the same name. File names are listed at the top of `audio.js`.

## Level 2: the vents
A door stands on its own somewhere far out in the field, behind where you start, hidden in a thicket of trees and bushes with its back to you. "enter the door" only shows once you are within about 15 m. Walk into it and you are in the vents: a dark maze of rusty ducts (the same 12 x 12 maze for everyone). Spin all 8 dreidels by touching them; they are in dead ends. The hatch at the far end says how many you have spun ("X dreidels") and only opens at 8, taking you on to the Poolrooms. The Mimic is down there too (it first turns up 70-110 s after you arrive, then every 200-280 s like above) and it knows its way round the ducts. Players in the vents share the dreidel count. If you go back down alone, the dreidels reset.

## Level 3: the Poolrooms
The hatch out of the vents now leads to the Poolrooms: filthy tiled rooms that go on and on (15 x 15 rooms), with archways, pillars and a dozen bodies of water, many spreading over several rooms. Most of the lights are dead, some flicker, and the dark swallows everything a few rooms away. To leave:
- Turn all **7 valves** (red wheels on the walls). Grab a wheel with the **grip button** and wind your hand round it **4 full turns**; it goes green when done.
- Put **4 fish** in the **bucket** by the exit: the **Clownfish**, the **Octopus**, the **Pike** and the **Pufferfish** (it blows up when you take it out of the water). They swim in the pools; grab one with the grip button and let go over the bucket.
- Pikes bite anything of yours that goes in their water. A bite flashes red; sometimes it kills you. Reach in with your hand already closed (grip held) and a pike that comes for it gets caught instead. You can grab a pike anywhere along its body, and any of the pikes counts as the Pike. The one you carry sometimes bites your hand and gets dropped; pick it back up off the floor.
- The text over the exit shows "X/7 valves" and "X/4 fish". When both are done the exit takes you back to the field. Everyone in the Poolrooms shares the valves and the bucket.

## Blood and Siphus
- **Blood** (field, vents and Poolrooms; folded down smaller to fit in the ducts): every 110-125 seconds it is suddenly somewhere, screams the Mimic's scream, and rushes at one player extremely fast with the Mimic's footsteps. It's animated now: when it appears it rears up, twitching, its neck snapping round to stare at you; then its three legs scuttle in a frantic three-beat run, body hunched forward and neck whipping. When it reaches you it is gone. It never kills.
- **Siphus** (Poolrooms only, there are two of them): blind and deaf, so nothing you do changes where it goes. It wanders, stops to feel around, and sometimes runs. Its footsteps are the Mimic's. If you touch it, you die.
- **The Mimic** is in every level.
- When something that can kill you is close, the edges of your view go dark red and pulse with a heartbeat in your hands, faster as it gets closer.

## Dying
Whatever got you is suddenly right in your face, the view shakes, the screen strobes red and black, then it goes black with "ТЫ УМЕР" twitching on it while your heartbeat thumps in the controllers, and you wake up back at the start of the level.

## Badges
The board next to spawn lists 18 badges (meeting yourself, going through the door, all dreidels, all valves, the fish, getting out of the Poolrooms, talking to the Mimic, walking with it, surviving it, dying, Blood, Siphus, a pike bite, the events, playing with someone, new colours). They are saved on your headset.

## Events
- Every 180-200 seconds your screen goes black for 8 seconds while `RepeatBlackscreenAudio.mp3` repeats.
- With 2 or more players, every 300-350 seconds everyone's face goes black. 10 seconds later the screen turns grey, everyone freezes where they are like statues (only their heads turn to stare at you, faces still black) for 15 seconds while `everyone_looks_at_you_event.mp3` plays. Then they come back to life and the black screen happens.
- **ТЫ** (works alone too): every 250-300 seconds the world goes silent and somewhere at the edge of your sight stands you: your body, your colours, your name, a black face, mirroring what you did a second ago. It never moves while you watch it. Every time you look away it is closer, and you hear one footstep. When it reaches you it looks into your face, and the lights go out for a moment. Everyone gets their own. It doesn't kill.
- **The fifth event** (works alone too, every 270-330 seconds, everyone at once; what you get depends on where you are):
  - **Field - ТУМАН (fog):** a thick fog rolls in over the field and the sky, the ambience dies, footsteps circle you in the fog getting closer, and a tall black shape stands at the edge of what you can see. Look at it for a moment and it's gone. 30 seconds.
  - **Vents - СТУК (knocking):** the lights die and something bangs its way through the ducts toward you, louder and faster, until it's right above you. Then the lights come back.
  - **Poolrooms - ПОТОП (flood):** every light goes mad and the water rises over all the floors (your hands splash in it), then drains away.
- One player's headset keeps the clock, so it happens to everyone at the same moment, whichever level they are on.
