# 🦈 Shark Safety Checker

An interactive Python tool that turns the **Global Shark Attack File** into a beach-safety check: pick a location, a month and a time of day, and get a danger score, a safety grade and the seasonal pattern of past incidents.

Ironhack Data Analytics Bootcamp · team project · September 2026

---

## What it does

| Feature | How it works |
|---|---|
| **Location search** | Search by beach, city, state or country, with text cleaning and case-insensitive matching |
| **Danger score** | Weighted by severity: 3 points for a non-fatal incident, 12 points for a fatal one |
| **Safety grade** | S (minimal risk) · A (very low) · B (low/moderate) · C (elevated) · F (high) |
| **Seasonal chart** | Monthly distribution of incidents drawn in the output, with your chosen month highlighted |
| **Report an incident** | A form that adds a new incident (location, date, time of day, fatal or not) to the dataset |

Two versions are included: an interactive one with dropdowns and buttons (`ipywidgets`) and a text-only one for the terminal.

## Data

`GSAF5.csv` from the [Global Shark Attack File](https://www.sharkattackfile.net/). The notebooks clean dates, countries, locations, time of day and fatality, then save the result to `cleaned_shark_attacks.pkl`.

## Files

```text
├── IPYVersion_1.ipynb           # Interactive version (ipywidgets)
├── TerminalVersion.ipynb        # Text-only version
├── GSAF5.csv                    # Raw data
├── cleaned_shark_attacks.pkl    # Cleaned data used by the app
└── Beach Safety Tool - Shark Incident Analysis.pptx   # Final presentation
```

## How to run

```bash
git clone https://github.com/pietrog-DA/TeamSharpShark.git
cd TeamSharpShark
pip install pandas ipywidgets jupyter
jupyter notebook IPYVersion_1.ipynb
```

Run all cells, then use the dropdowns at the bottom of the notebook.

## Tech stack

Python · pandas · regular expressions · ipywidgets · Jupyter
