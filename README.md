<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset=".github/images/cover.jpg">
  <source type="image/avif" srcset=".github/images/cover.avif">
  <img src=".github/images/cover.webp" width="100%" alt="Music Suggester: tell it how you feel and it picks the song">
</picture>

<p align="center">Tell it how you feel. It picks the song.</p>

A small desktop app that reads a phrase like "feeling calm tonight", works out the mood, and suggests a matching song from a dataset of 114,000 tracks.

## How it works

1. You type how you're feeling into a Tkinter window.
2. Keywords in the phrase sort it into a mood: happy, sad, relaxed or motivated.
3. Every track in the dataset is labeled with a mood from its audio features.
4. The app picks a random track that matches yours.

## Run it

```bash
git clone https://github.com/Thespaceblade/Music-Suggester.git
cd "Music-Suggester/ML Project Music"
pip install pandas
python Music_Suggester.py
```

## Built with

Python, pandas and Tkinter.
