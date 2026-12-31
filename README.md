# HRV Coherence Visualizer

A simulated beating heart that answers to your breath. Move the breathing slider and watch heart rate variability (HRV), its spectrum and its coherence change together, inside an illustration of the heart's field.

Live: https://lilrobodue.github.io/HRV-Coherence-Visualizer/
Or download the folder and open `index.html`. There is nothing to install; the page is one file and draws with WebGL 2.

## What you can do

- Set the breathing rate from 3 to 20 breaths a minute, or choose a state: High Coherence, Neutral, Stressed, Chaotic.
- Turn on "Breathe along" for a ring that opens and closes in even time at the chosen rate. Above 12 breaths a minute it is for watching only.
- Come closer, turn the heart, and name its parts.
- Change the heart's own rhythm, its resting rate and how restless it is.
- Copy the address to share the view you made.

## How it is calculated

1. **Heart rate** = a resting rate + a swing that follows the breath + slow drifts and small irregularities. All of it is smooth and seeded, so every visit starts the same. The swing follows a damped resonance curve that peaks near 0.1 Hz, about 6 breaths a minute.
2. **Beats** come from an integral pulse frequency modulation (IPFM) model: heart rate / 60 is added up over time, and each whole number is a beat.
3. **Everything else is measured from those beats**, over the last 256 seconds: average rate, SDNN, RMSSD, SD1 and SD2, and a power spectrum (intervals read at 4 Hz, trend removed, Hann window, 1024-point FFT).
4. **Coherence** uses HeartMath's published method: the highest peak between 0.04 and 0.26 Hz, the power in a 0.03 Hz window around it, divided by all the remaining power. A breath faster than 0.26 Hz, 15.6 a minute, lies above that range: none of its wave is counted, and the page says so.

The strength of the heart's magnetic field is a simple estimate: 50 picotesla at 3 cm from the chest (reported readings run from about 10 to 100), a heart center 7 cm inside it, and a dipole that weakens with the cube of the distance.

The field lines are an illustration: a dipole's lines, drawn tidier as coherence rises. The page marks each statement as Measured, Model, Framework or Open.

This is a simulation, not a medical device.

## Sources

- HeartMath Institute, *Science of the Heart*: [Coherence](https://www.heartmath.org/research/science-of-the-heart/coherence/) and [Energetic Communication](https://www.heartmath.org/research/science-of-the-heart/energetic-communication/)
- Hirsch and Bishop 1981, [Respiratory sinus arrhythmia in humans](https://journals.physiology.org/doi/abs/10.1152/ajpheart.1981.241.4.H620)
- Lehrer and Gevirtz 2014, [Heart rate variability biofeedback: how and why does it work?](https://www.frontiersin.org/articles/10.3389/fpsyg.2014.00756/full)
- Shaffer and Ginsberg 2017, [An overview of heart rate variability metrics and norms](https://www.frontiersin.org/articles/10.3389/fpubh.2017.00258/full)
- Mateo and Laguna 2000, [the IPFM model](https://diec.unizar.es/~laguna/personal/publicaciones/HT-TBME00.pdf)

Part of the Unified Lewis Framework. Created by the Lewis Family.
