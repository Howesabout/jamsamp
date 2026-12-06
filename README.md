# Jamsamp

A simple sampler that runs in Chrome (or any modern browser) using the Web Audio API. Everything is one file, `index.html`, with no build step. It's a sister project to [Jamotron](https://github.com/Howesabout/jamotron), [Jamogan](https://github.com/Howesabout/jamogan), [Jammond](https://github.com/Howesabout/jammond) and [Jambass](https://github.com/Howesabout/jambass).

Open `index.html` in Chrome, click a pad, and play the keyboard. Four demo sounds are loaded on your first visit.

## Get a sound

- **Mic** or **Line in**: pick the input from the list, set the input gain with the level meter, and press **Record** (or `R`). Press it again to stop. Echo cancellation, noise suppression and auto-gain are turned off so music isn't mangled, and nothing is played back while you record, so there's no feedback. Line in records in stereo when the input has two channels.
- **Start when sound starts** waits for you to play before it begins recording.
- **File**: load WAV, MP3, OGG, FLAC or M4A files, or drop them onto a pad. Several files fill the next empty pads.
- Recordings stop by themselves after 60 seconds, and the silence at each end is trimmed automatically.

## Trim

Drag the start and end markers on the waveform (or use the arrow keys; add Shift for the end marker). **Auto-trim**, **Crop**, **Normalise**, **Reverse**, **Save WAV**, **Clear pad** and one step of **Undo**.

## Shape and map

Each pad has volume, tune, fine tune, attack and release, plus **Loop while held** and **Play to the end** (one-shot).

The keyboard plays in one of three ways:

- **Selected pad**: the chosen pad across the whole keyboard, pitched from its root note
- **Kit**: pads 1–12 on C4–B4, one per key, at their own pitch
- **Zones**: each pad has its own lowest key, highest key and root note, and pads that overlap layer. **Set by key** lets you press a key to set any of these.

Play with the mouse, multi-touch, the computer keyboard (`A`–`'` white keys, `W E T Y U O P` black keys, `Z`/`X` octave) or a MIDI keyboard in Chrome (velocity-sensitive).

Your samples and settings are kept in the browser between visits. Jamsamp is silent until you play it.

Recording needs the page served from `https://` or `localhost` in some browsers. Chrome also allows it from a local file.
