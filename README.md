# How Much Does Language Matter? Turkish Localization on Steam

Final project for *Advanced Data Science* (Fall 2026).

## Research question
Turkish is one of the most common review languages on Steam, yet many games do not
offer Turkish. This project measures how much language support matters for Turkish
players: does it reach more of them, and how much of the satisfaction gap between
Turkish- and English-speaking players does it close? We compare reviews in 8 languages
**within the same game**, so the quality of the game itself is held constant.

## Data
Public review summaries and store information scraped from Steam store pages
(about 1,000 games × 8 languages). No surveys and no personal data.
Raw data is not included in this repository.

## Pipeline
| Notebook | Step |
|---|---|
| `01b_pilot_languages.ipynb` | Pilot: test scraping in 8 languages |
| `02_data_collection.ipynb` | Scrape store pages (in progress) |
| `03_cleaning.ipynb` | Build the game–language table |
| `04_exploration.ipynb` | Exploratory analysis |
| `05_modeling.ipynb` | Fixed-effects regressions, robustness, classification |

## Status
🚧 Work in progress — results expected by December 28, 2026.

