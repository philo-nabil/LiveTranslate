# LiveTranslate: Real-Time Speech-to-Speech Translation

Speech Processing final project, Alexandria National University.

The program listens to English speech from the microphone and speaks the Arabic
translation through the headphones. It uses three pretrained models from
Hugging Face, with no training and no paid API:

| Step | Model |
|------|-------|
| Speech recognition (English) | `openai/whisper-base.en` |
| Translation (English to Arabic) | `Helsinki-NLP/opus-mt-en-ar` |
| Arabic speech synthesis | `facebook/mms-tts-ara` |
| Bonus: language detection and transcription (English, French, German) | `openai/whisper-base` |
| Bonus: French / German to English translation | `Helsinki-NLP/opus-mt-fr-en`, `Helsinki-NLP/opus-mt-de-en` |

Pipeline:

```
Microphone -> mono 16 kHz -> 3-5 s chunks (cut at pauses) -> Whisper -> English text
           -> MarianMT -> Arabic text -> MMS-TTS -> Arabic audio -> headphones
```

## Team

| Name | ID | Responsibilities |
|------|----|------------------|
|      |    | Integration lead |
|      |    | Audio capture and processing |
|      |    | ASR and translation |
|      |    | Arabic TTS and playback |
|      |    | GUI |
|      |    | Testing and evaluation |

## Folder structure

```
LiveTranslate.ipynb     the whole project (run it from top to bottom)
requirements.txt        Python packages
data/references.csv     sentences to read + reference English text and Arabic translation
data/clips/             recorded test clips (input WAV files, 16 kHz mono)
data/live/              the one-minute live recording
outputs/clips/          Arabic speech for each test clip (output WAV files)
outputs/live/           Arabic speech from the one-minute live demo
outputs/gui/            WAV files exported from the GUI
results/                results tables (CSV) written by the notebook
```

The `data`, `outputs` and `results` folders are created by the notebook when it runs.

## How to run (Windows)

1. Install Python 3.15 (64-bit) and create a virtual environment:

   ```
   py -3.15 -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Start Jupyter and open `LiveTranslate.ipynb`:

   ```
   jupyter notebook
   ```

3. Wear headphones, so the Arabic audio does not go back into the microphone.

4. Run the cells from top to bottom (Kernel > Restart & Run All also works).
   - The first run downloads the six models (about 1.6 GB). Later runs use the
     Hugging Face cache.
   - The recording cell asks each speaker to press Enter and read a sentence
     out loud. Clips that are already recorded are skipped, so you can run the
     notebook again without recording everything again.
   - The one-minute live demo cell asks you to press Enter, then records for
     65 seconds. Read the paragraph shown above the cell while it records. To record it again, delete
     `results/live_demo.csv`.
   - The GUI cell shows Start/Stop buttons. Use it to try live translation.

## What is the reference text?

The reference text is the correct answer that we compare the model output to.
Each speaker reads a fixed sentence from `data/references.csv`, so the
reference English transcript is exactly that sentence. The file also has a
reference Arabic translation of each sentence. Word Error Rate (WER) compares
the Whisper transcript with the reference English sentence.

## Results

The notebook writes the results to `results/` after you record the clips and
run it:

- `results/clip_results.csv`: WER, translation, chrF and delay for each test clip
- `results/summary.csv`: average WER, chrF and delays of the test clips
- `results/live_demo.csv`: chunk-by-chunk results of the one-minute demo, with the live
  delay from the end of each chunk until Arabic playback starts
- `results/language_detection.csv`: bonus language detection results

## Notes

- The bilingual human rating of translation and speech quality was not done.
  The notebook gives an automatic chrF score for the translation instead.
- `facebook/mms-tts-ara` is licensed CC-BY-NC 4.0 (non-commercial use only),
  which is fine for a course project.
