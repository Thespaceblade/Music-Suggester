<h1 align="center">Music Suggester</h1>

<p align="center">Tell it how you feel. It picks the song.</p>

<img src=".github/images/banner.png" width="100%" alt="Music Suggester">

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
