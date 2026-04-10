# Drum Designer / Analysis Forge

The Drum Designer architects percussion by combining exponential pitch-drop envelopes with simulated filter behaviors. 

Unlike the other tabs that generate raw math strings, **this tab exports a `.xpf` instrument file**. This is done so the instrument's built-in filters can be controlled externally, as simulating FIR filters using `last(n)` math has limitations.

### Mode 1: Manual Drum Designer
Shape a drum sound entirely from scratch using mathematical approximations.
* **Body Waveform:** Choose the core oscillator (Sine, Triangle, Square, Sawtooth).
* **Base Pitch & Pitch Punch:** Sets the resting frequency and the initial exponential frequency drop (the "thump" of a kick drum).
* **Decay Speed & Exp Curve:** Shapes the volume tail.
* **Filter Sim & Snap:** Approximates Cutoff and Resonance to give the transient a "click" or "snap".
* **Noise Mix:** Blends white noise into the signal (essential for Snares and Hi-Hats).

### Mode 2: Analyze Sample Mode
Load an existing `.wav` drum sample, and the suite will analyze it.
* **Trim:** Select specific start and end points of the sample (0.1% precision).
* **Analysis:** The engine will recommend filter settings and attempt to approximate the sample mathematically.

> ⚠️ **Notice:** Panning must be set manually in LMMS. Filters within the math string are simulated approximations.