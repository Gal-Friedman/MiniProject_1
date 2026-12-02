# Mini-Project #1: Neural Spike Modeling & Laptop Market EDA

This repository contains the code, figures, and documentation for Mini-Project #1 (*Neuroscience Data Analysis with Python*, due December 3, 2026).

- `Q1_neural_spikes.ipynb`: Simulates Regular, Irregular (Poisson), and Bursting spike trains over 5 seconds, compares their firing patterns and ISI statistics, runs validation checks, and tests stability across multiple random seeds.
- `Q2_laptop_analysis.ipynb`: Audits `laptop_price_dataset.csv`, standardizes operating systems and extracts storage types, investigates three analytical questions, analyzes outliers, and summarizes findings and limitations.
- `AI_USAGE.md`: Documents AI assistance, verification steps, and critical review of model/analysis choices.

## Repository Structure

MiniProject_1/
├── README.md
├── requirements.txt
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── laptop_price_dataset.csv
├── AI_USAGE.md
└── figures/
    ├── q1_firing_patterns_analysis.png
    ├── q1_realizations_comparison.png
    ├── q2_ram_company_price.png
    ├── q2_screen_size_resolution.png
    ├── q2_company_weight.png
    └── q2_outliers_analysis.png

## Setup & Usage

1. Install the required packages from `requirements.txt` (such as `numpy`, `pandas`, `matplotlib`, `seaborn`, and `jupyter`).
2. Open `Q1_neural_spikes.ipynb` and `Q2_laptop_analysis.ipynb` in Jupyter or VS Code and run all cells from top to bottom.