# Music Analyser

A desktop tool for separating instruments from audio files and transcribing melody notes to PDF. Built for research on music. Runs on Windows, macOS, and Linux.

---

## Features

- Instrument separation using STFT + NMF, Wiener filtering, or Deep Learning (PyTorch / TensorFlow)
- Melody note transcription using pYIN pitch tracker — outputs a PDF with onset times, note names, and MIDI numbers
- Clean dark-themed GUI (PyQt6)
- Modular design — swap the separation backend without changing the interface

---

## Quick Start

```bash
pip install -r requirements.txt
python main.py
```

<!-- --- -->

## Demo

<!-- Add a demo GIF here -->
<!-- ![Demo](demo.gif) -->

<!-- *(Record a short screen capture of the tool running and save it as demo.gif in this folder.)* -->

<!-- --- -->

## Project Structure

```
audio_tool/
├── main.py            # Main application window and worker threads
├── requirements.txt   # Python dependencies
└── README.md
```

---

## How It Works

**Instrument Separation**
1. Audio is loaded with Librosa and converted to a stereo array.
2. STFT is applied: X[k] = Σ x[n] · w[n] · e^(−j2πkn/N)
3. The magnitude spectrogram |X| is factorised using NMF into W (basis spectra) and H (time activations).
4. Each component is reconstructed and saved as a separate WAV file.
5. When a Deep Learning method is selected, a U-Net model processes the spectrogram instead.

**Note Transcription**
1. pYIN estimates the fundamental frequency (F0) frame by frame.
2. Onset detection finds note boundaries from spectral flux.
3. Each note's average F0 is converted to a MIDI number and note name.
4. Results are written to a PDF using ReportLab.

---

## Notes

- For best results on music, use WAV or FLAC (not compressed MP3).
- Deep Learning modes require PyTorch or TensorFlow to be installed separately (see requirements.txt).
- Output files are saved to `~/MusicAnalyser_Output/` by default.
