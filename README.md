<p align="center"><img src="sDS.png" width="500"></p>

# sDS

An mGB-style MIDI synthesizer for the Nintendo DS and DS Lite. Your DS
becomes the instrument: send it MIDI from a keyboard, sequencer, or DAW
through the mDS slot-2 cartridge, and it plays the notes on the DS sound chip
with pulse, wave, noise, FM, and mic-sampler voices. See the [mDS - NDS MIDI Cart](https://github.com/HobbyChop/mDS), the
baseline ROM the cart for adding MIDI capability to the NDS.


Made by hobbychop.

## Getting started

1. Copy `sds_synth.nds` onto your slot-1 flashcart and launch it.
2. Put the mDS cartridge in the slot-2 port.
3. Press A to detect the cart. The top screen shows when it is connected.
4. Plug MIDI into the mDS and play.

The top screen is your monitor: cart connection, the current mode, how many
of the 16 hardware voices are sounding, a map of every channel's voice type,
and a live oscilloscope of the audio output. The bottom screen is the LAB,
where you shape the sound with the d-pad; as you edit, it draws the current
instrument's attack/decay/sustain/release envelope as a live graph.

## Playing it

Switch between three modes with B.

Mono is the classic mGB layout: nine separate instruments (MIDI channels
1-9), each one monophonic. The default voices are spread across the channels:

- Channels 1 and 2: pulse
- Channel 3: wave
- Channel 4: noise
- Channels 5 and 6: FM
- Channels 7, 8, 9: pulse, wave, FM

Send a Program Change on a channel to change its voice (0 pulse, 1 wave,
2 noise, 3 FM, 4 sampler), so any channel can be any voice; the monitor's
channel map updates to match. You can also change it on the device: the TYPE
row at the top of each channel's LAB page cycles the voice.

Semi is the same per-channel layout as Mono, but each channel can play
chords: extra notes borrow from a shared pool of six spare voices (first
come, first served) using that channel's settings. The pool is shared across
all channels, so a big chord on one channel uses it up.

Poly turns the whole synth into one instrument that plays chords. Choose its
voice (pulse, wave, noise, or FM) in the LAB, by Program Change, or with
CC 21.

Channel 10 is always a General MIDI drum kit in every mode. The note number
picks the drum (36 kick, 38 snare, 42 closed hat, 46 open hat, and so on).
The DRUMS page in the LAB tweaks the kit: pick a drum, then set its tune,
decay, level, and pan, plus the master level for all of them.

Pitch bend defaults to two semitones and honours the standard RPN bend-range
message for wider ranges; note velocity sets loudness.

Each channel can also glide between notes (portamento) and play shifted by up to
two octaves; set GLIDE and OCTAVE in the LAB or over MIDI (CC 5 and CC 26). Glide
is polyphonic, so chords slide too.

## Buttons

- A: detect the cart
- B: cycle Mono / Semi / Poly
- Start: open the PRESETS page
- D-pad up and down: pick a setting in the LAB
- D-pad left and right: change the value
- L and R: switch LAB page (channels, DRUMS, SAMPLES)
- X, Y, Select: on the PRESETS page, save / load / rename a slot

## Shaping the sound

Every setting in the LAB also responds to a MIDI control change, so you can
play it by hand or automate it from your sequencer. The LAB shows only the
controls that apply to the current voice type; all of them are listed below.

Performance

- CC 7: Volume
- CC 10: Pan (64 = center)
- CC 1: Vibrato depth
- CC 76: Vibrato rate (speed, not depth)
- CC 77: Pitch sweep (64 = off, below sweeps down, above sweeps up)
- CC 5: Portamento glide (0 = off, higher slides slower; works on chords too)
- CC 26: Octave shift (per channel, two octaves down to two up)

Envelope

- CC 73: Attack
- CC 75: Decay
- CC 70: Sustain
- CC 72: Release

Tone

- CC 16: Pulse duty
- CC 17: FM depth
- CC 18: FM ratio
- CC 79: FM feedback
- CC 19: Noise rate
- CC 20: Wave waveform
- CC 21: Voice type

Panic and reset

- CC 120: All sound off
- CC 121: Reset controllers
- CC 123: All notes off

## Sampler

The SAMPLES page (L/R past DRUMS) records short clips from the DS microphone
and plays them back pitched by the note you press, like a lo-fi sampler. There
are 32 slots.

- Up and down pick a slot; left and right jump by 8.
- A records about 3 seconds from the mic into the selected slot. The synth
  mutes while recording, and the clip is boosted to full volume so even quiet
  mic takes are usable.
- X plays the selected slot so you can hear the recording.
- Y cycles the mic gain.

To play a recording, set a channel's voice to SAMPLER (Program Change value 4,
CC 21, or the POLY voice). Then on that channel's LAB page:

- SLOT picks which recording it plays.
- ROOT is the note that plays the clip at its recorded pitch; other notes
  resample it up or down. FINE nudges the pitch between semitones.
- START and END trim dead space off the front and back of the clip.
- MODE sets playback: ONCE plays the whole clip, GATE plays only while the key
  is held (stops at note-off), LOOP loops the clip so held notes sustain.
- DRIVE is a loudness boost (overdrive) to push the sample much louder.

Recordings are saved to your SD card (one file per slot) and reload at boot.
With no SD card they work for the session only.

## Presets

The PRESETS page (press Start) holds 32 slots, each a snapshot of the whole
synth: all nine channels, the poly instrument, and the full drum kit (the
master level plus every drum's tune, decay, level, and pan).

- Up and down pick a slot; left and right jump by 8.
- X saves the current synth into the slot and Y loads it back, each after an
  A=yes / B=no confirmation.
- A resets the whole synth to defaults (also confirmed); your recordings and
  saved presets are kept.
- Select renames the slot (up and down change the letter, left and right move
  the cursor, Select again to finish).

Presets are written to your SD card as `sds_presets.dat`, so they survive a
power-off. If the card cannot be opened they still work for the session.

Your working setup also auto-saves to the SD a moment after you stop editing
and reloads at boot, so the synth comes back the way you left it without having
to save a preset first.

Send MIDI **CC 80** with a value of 0-31 to recall that preset slot from a
sequencer or controller.

## License

Released under CC BY-NC-SA 4.0. You are free to use, change, and share sDS for
non-commercial purposes, with attribution, under the same license. Selling sDS
or mDS units is not allowed.

You can make, perform, record, and sell music with it. The license only
restricts selling the device or the software itself.

The names sDS and mDS are reserved by the author. For commercial use, get in
touch through hobbychop.com.
