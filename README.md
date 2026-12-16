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
| Marwan |    | Setup, loading the models, ASR and English-to-Arabic translation, audio helpers, German recordings |
| Ahmed |    | Integration lead: full pipeline, live translator and playback, English and French recordings, live demo |
| Amer |    | Arabic TTS, multilingual ASR, GUI, bonus |
| Philo |    | Learning objectives, testing and evaluation, discussion of the results |

## Folder structure

```
LiveTranslate_GPU.ipynb the final project, run on an NVIDIA GPU (run it from top to bottom)
LiveTranslate_CPU.ipynb the earlier CPU-only version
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

   For the GPU notebook, install the CUDA build of PyTorch instead of the
   default one. Pick the command for your CUDA version on
   https://pytorch.org/get-started/locally/, for example:

   ```
   pip install torch --index-url https://download.pytorch.org/whl/cu128
   ```

   Without an NVIDIA GPU the GPU notebook still runs, on the CPU in fp32.

2. Start Jupyter and open `LiveTranslate_GPU.ipynb`:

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
- `results/human_evaluation.csv`: 1-5 ratings of meaning and intelligibility of the Arabic output
- `results/live_demo.csv`: chunk-by-chunk results of the one-minute demo, with the live
  delay from the end of each chunk until Arabic playback starts
- `results/language_detection.csv`: bonus language detection results
- `results/human_evaluation_bonus.csv`: 1-5 ratings of the French and German clips' Arabic output

## Notes

- The bilingual human rating is done in the notebook (sections 6.4 and 8.4):
  a team member listens to each Arabic output and scores its meaning and
  intelligibility from 1 to 5.
- `facebook/mms-tts-ara` is licensed CC-BY-NC 4.0 (non-commercial use only),
  which is fine for a course project.
