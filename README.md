# People You May Know — Social Recommendation System

A social graph recommendation system built with pure Python (no pandas/NumPy), simulating a "People You May Know" and "Pages You Might Like" feature for a social media platform.

## Overview

This project analyzes a raw user data dump, cleans it, and builds two recommendation features based on mutual connections:

1. **People You May Know** — suggests users who share mutual friends but aren't already connected, ranked by number of shared connections.
2. **Pages You Might Like** — suggests pages liked by a user's friends but not yet liked by the user, ranked by popularity among their network.

## Project Structure

| Notebook | Description |
|---|---|
| `01_data_analysis.ipynb` | Loads and explores the raw user data dump to understand its structure. |
| `02_data_cleaning.ipynb` | Cleans the data — removes users with missing names, deduplicates friend/page entries, and standardizes formatting. |
| `03_people_you_know.ipynb` | Implements the mutual-friends recommendation algorithm. |
| `04_pages_you_might_like.ipynb` | Implements the page-recommendation algorithm based on friends' liked pages. |

## Data Files

- `data.json` — original raw dataset
- `cleaned_data2.json` — cleaned dataset after preprocessing
- `massive_data.json` — larger dataset used for testing recommendations at scale

## How It Works

Both recommendation features use the same core idea: build a lookup table (dictionary) mapping each user to their friends/liked pages, then for each user, look at what their *friends* are connected to. Anything a friend has that the user doesn't gets counted — items appearing across more friends rank higher as suggestions.

## Tech Stack

- Python (standard library only — no external data libraries, by design)
- Jupyter Notebook

## Getting Started

```bash
git clone https://github.com/kkosireddyrohitvinay-svg/people-you-may-know.git
cd people-you-may-know
jupyter notebook
```

Run the notebooks in order (01 → 04) to follow the full pipeline from raw data to recommendations.
