# Audio Recorder (Python)

A short script that records four seconds of audio from the microphone and saves it as a WAV file.

## Features

- Records stereo at 44.1 kHz
- Saves as `recording_<number>.wav`

## Built with

- Python

## Getting started

1. Install Python 3.
2. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/code-preacher/Audio_Recording.git
   cd Audio_Recording
   pip install sounddevice scipy wavio
   ```
3. Run it:

   ```bash
   python main.py
   ```

## Notes

- `requirements.txt` lists `random`, which is part of Python and cannot be installed with pip, so use the command above.
- Change `duration` in `main.py` to record for longer.
