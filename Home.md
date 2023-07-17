
MeatMuddy is a drum machine, inspired by the BeatBuddy.

## Concept

If you are not aware of the BeatBuddy drum machine, you might look into it, to see if it suits your use case better, 
being a production grade pedal able to produce sound on it's own. I do no have one, but reviews are mostly positive.

Basic idea of both Beatbuddy and Meatmuddy is to provide drum songs as a backing track, composed of the drum loops.
Also, main feature is that you have flexibility of switching between song parts with a foot controls, and spice drums with drum fills on demand in real time.

This way you can use prerecorded drums without loosing spirit of the live performance.

## MeatMuddy
My own use case requires keeping weight of my gear as low as possible, so having a separate pedal is off the table.
Luckly, MOD DUO X  (MDX) fx processor  already has plugins which are able to play drum sounds if MIDI notes are streamed to it.
As result, it is possible to achieve similar functionality with MIDI-only approach.

Therefore, I had implemented a drum machine as software running on top of Raspberry Pi Zero W, written in python - Meatmuddy.
It syncs to tempo provided by MDX, and sends drum midi notes back to MDX for producing drum sounds.

Thanks to the tempo sync, it can stay in sync with LP3 Looperlative looper plugin, or delays, or whatever other plugins on MDX side are binded to the bpm.

![image](https://github.com/ignis32/meatmuddy_rpi/assets/12759924/0d3f6585-6c1b-43cd-83a8-e1a4c8a7c5d5)

## Why RPI0W (Raspberry Pi Zero W)

RPI0W can mimic a class compliant USB MIDI device using g_midi kernel module, and therefore can be connected to MDX using USB connection.
RPI0W power consumption is below limit of the current which USB A port on the MDX can provide, so it can be powered and send data by the same cable.
RPI0W has onboard wifi, which allows to upload new midi files via ssh and edit songs via the web interface.

## How does it looks like

Meatmuddy controlled by M-wave Chocolate
![image](https://github.com/ignis32/meatmuddy_rpi/assets/12759924/52b24127-0483-44cc-ad2b-de3824741f48)

Interface for playing groove
![image](https://github.com/ignis32/meatmuddy_rpi/assets/12759924/b7be4e3d-8f27-4aff-b897-e62ed87c6d19)

Interface for choosing song
![image](https://github.com/ignis32/meatmuddy_rpi/assets/12759924/501dff1c-0200-40ac-bc99-8c6efc4b624c)

## What is the song structure

Song is composed from the midi clips, located in midi_lib folder localted on rpi0w.
Each song is a json, describing

* intro groove
* outro groove
* sections consisting of the groove and a list of fills you can insert.

Song structure can be edited  in the web interface of meatmuddy.
![image](https://github.com/ignis32/meatmuddy_rpi/assets/12759924/4a5c04dd-fd5e-41bd-917a-2e7d0a25c4fe)

Technically, song structure is described as a json:

 `{`
  `"name": "Blues 100 Cold Shock",`
  `"tempo": "110",`
  `"time_signature": "4/4",`
  `"bar_limit": "2",`
  `"intro": {`
    `"groove": "midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Intro Fills/Intro Fill 4.mid"`
  `},`
  `"outro": {`
    `"groove": "midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Outro Fills/Outro Fill 3.mid"`
  `},`
  `"song_parts": [`
    `{`
      `"name": "1",`
      `"groove": "midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Grooves/Cold Hat.mid",`
      `"fills": [`
        `"midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Ride Fills/Ride Fill 01.mid",`
        `"midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Ride Fills/Ride Fill 02.mid"`
      `]`
    `},`
    `{`
      `"name": "2",`
      `"groove": "midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Grooves/Cold Ride.mid",`
      `"fills": [`
        `"midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Hat Fills/Hat Fill 01.mid",`
        `"midi_lib/groove_monkee/groove_monkee_free_midi_gm/Groove Monkee Free MIDI GM/Blues Classics/110 Cold Shock/Open Hat Fills/Open Hat Fill 01.mid"`
      `]`
    `}`
  `]`
`} `
