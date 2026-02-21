# Real-Time Speech Enhancement Using Spectral Subtraction

## Overview
A real-time signal processing application built to clean degraded audio signals. This system captures noisy speech, estimates the background noise profile, and applies Spectral Subtraction followed by Wiener Filtering to significantly improve speech intelligibility in telecommunications or voice-activated environments.



## Tech Stack
* **Language:** Python
* **Libraries:** SciPy (Wavfile processing), NumPy, Matplotlib

## Methodology
* **Spectral Subtraction:** Removes the estimated noise magnitude spectrum from the noisy speech spectrum.
* **Wiener Filtering:** Applies a statistical approach to further refine the signal by minimizing the mean square error between the estimated and true signals.

## How to Run
1. Install dependencies: `pip install numpy scipy matplotlib`
2. Run the enhancement script: `python src/enhance_audio.py --input data/noisy_sample.wav`
3. View the generated comparative spectrograms in the output directory.
