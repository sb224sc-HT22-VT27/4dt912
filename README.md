# 4DT912 Project: Spotify Tracks

Visual analytics of the Spotify Tracks Dataset (Kaggle, `maharshipandya/spotify-tracks-dataset`).

## Contents

- Task notebooks
- Assignment reports (`docs/`)

## Run

```bash
python -m venv .venv
source .venv/bin/activate # or .\.venv\Scripts\activate
pip install -r requirements.txt
```

The dataset is downloaded with `kagglehub` if no `dataset.csv` is found next to the notebook. Sampling is reproducible (`SEED = 42`, 50 tracks per genre, one row per `track_id`). MDS takes about 90 s per run; lower `N_PER_GENRE` if the evaluation is too slow or uses too much memory.
