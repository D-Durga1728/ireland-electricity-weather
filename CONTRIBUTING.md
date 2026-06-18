# Contributing

Thank you for your interest in this project.

## Getting Started

1. Fork the repository
2. Download the data files from the two Kaggle datasets (see `data/README.md`)
3. Open `Weather_Driven_Ireland.ipynb` in Google Colab
4. Upload all 30 data files when Cell 2 prompts you
5. Run all cells

## Data Sources

| Dataset | Kaggle Link |
|---|---|
| Met Éireann 24-station weather | https://www.kaggle.com/datasets/dariasvasileva/hourly-weather-data-in-ireland-from-24-stations |
| Ireland electricity data (EirGrid + prices) | https://www.kaggle.com/datasets/gamalielkan/ireland-electricity-data |

## Reporting Issues

If you encounter missing files, unexpected errors, or incorrect results, please open a GitHub issue with:
- The cell number where the error occurred
- The full error message
- Which files you uploaded and their exact filenames

## Suggesting Improvements

Pull requests are welcome. Potential areas for improvement:
- Extending the dataset to 2022–2025 (energy crisis period)
- Adding SHAP values for instance-level feature attribution
- LSTM / temporal convolutional network comparison
- Quantile regression for near-zero price events
- Real-time ENTSO-E API integration

## Code Style

- Keep all code runnable top-to-bottom in Google Colab without modification
- Maintain the cell numbering and markdown headings
- Do not hardcode file paths — all data is loaded from the `uploaded` dict via `files.upload()`
- Use `random_state=42` for all stochastic operations

## Team

| Name | GitHub |
|---|---|
| Durga Prasad Narsing | [@D-Durga1728](https://github.com/D-Durga1728) |
| Khushi Manoj Kadam | — |
| Tushar Meena | — |
| Shruti Rajesh Tuteja | — |
