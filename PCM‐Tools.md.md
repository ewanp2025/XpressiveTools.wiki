# PCM Sampler & Editor

The PCM tools allow you to convert standard audio files into mathematical arrays that Xpressive can read, allowing you to use custom samples without external samplers.

## PCM Sampler
Converts `.wav` files into mathematical expressions.
* **Bit Depth:** Choose between Uncompressed, 8-bit (Clean retro), or 4-bit (Gritty).
* **Sample Rate:** Supports 2000, 4000, 8000, and 16000 Hz. *(Note: 16,000Hz creates very large formulas that may slow down older CPUs like i5s).*
* **Max Duration:** Truncates long audio files to prevent crashes.

## PCM Editor (Amiga-Style UI)
A fully-featured sample manipulator that works directly on Xpressive "Nightly" string outputs. Paste a generated PCM string (e.g., `var s := floor(t * 8000)...`) into the source box to manipulate it.

**Available Operations:**
* **Chop / Trim / Loop:** Select visual ranges on the waveform canvas.
* **Time Stretch:** Alter the sequence BPM percentage without affecting pitch.
* **Pitch Detection & Flattening:** Detects the fundamental pitch, or flattens it to a monotone 440Hz (great for turning speech into vocoder carriers).
* **Retro FX:** Apply Wavefolding, Akai 12-bit Grime simulation, or Bitcrushing.
* **Transformations:** Reverse, Ping-Pong Loop, Fade In/Out, and Normalize.