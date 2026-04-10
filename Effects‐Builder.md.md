# Effects Builder

The Effects Builder takes a raw, dry mathematical expression and wraps it in DSP effect algorithms. Simply paste your base expression into the top box, configure the effect, and generate the modified string.

**Available Effects:**
* **Single-Tap Delay:** Basic echo with adjustable Delay Time and Wet Mix.
* **Recursive Echo (Pseudo-Reverb):** Uses room size and feedback decay for spatial simulation.
* **Chorus (Modulated Delay):** Sweeps a delay line using an LFO (adjustable Rate and Depth).
* **Saturation (Soft Clip):** Uses a `tanh()` curve to warm up signals without harsh digital clipping.
* **Hard Clipping (Overdrive):** Applies a gain multiplier and clamps the ceiling.
* **Bitcrusher (Quantization):** Reduces the bit-depth of the incoming formula.
* **Low-Pass Filter (1-Pole IIR):** Mathematical filter cutoff simulation.
* **Tremolo (AM):** Amplitude modulation for rhythmic volume swelling.