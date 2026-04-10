# Welcome to the Xpressive Sound Design Suite!

**Xpressive Sound Design Suite** is a sound synthesis toolkit built with Qt 6 and C++17, designed to compliment the **LMMS Xpressive** instrument. 

While LMMS Xpressive is incredibly powerful, the mathematical "language" of the time domain can be intimidating to users without prior digital signal processing (DSP) experience. This suite acts as a bridge—generating complex mathematical audio expressions (supporting both Legacy and ExprTk/Nightly parsing) via an intuitive, visual UI.

Instead of manually editing complex XML files or writing math formulas from scratch, you can quickly generate high-quality patches, percussion, and phonetic speech strings using physical sliders, dials, and presets.

## Workflow at a Glance
1. **Select a Mode:** Use the top tabs to choose your sound design environment (e.g., *Bessel FM*, *Modular Grid*, *PCM Sampler*).
2. **Configure Parameters:** Adjust sliders, load waveforms, and shape the sound visually.
3. **Generate:** Click the "Generate" button to produce the mathematical expression.
4. **Export:** Copy the generated string and paste it directly into your Xpressive engine environment in LMMS (usually in the `O1` field). *Note: The Drum Designer exports directly to a `.xpf` instrument file.*

---
*Created by Ewan Pettigrew (Copyright © 2026)* *Note: Phonemes were reverse-engineered from the 1982 SAM architecture (Commodore 64).*