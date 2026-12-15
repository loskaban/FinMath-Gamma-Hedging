# The Impact of Dealer Gamma Exposure and Delta-Hedging Frequency on Market Stability

Financial Mathematics final project, HSE University.

Authors: Sergeev Anton and Daunov David.

## About the project

We study how dealer gamma and hedging frequency affect market volatility and hedging errors. We use a simulated market with 200 agents and historical data from FRED (2018–2025).

## Files

- `Market_Model_Sergeev.ipynb` - data preparation and market model.
- `Statistical_Analysis_Daunov.ipynb` - calibration, experiments and statistical analysis.
- `SP500.csv`, `VIXCLS.csv`, `DGS3MO.csv` - historical data from [FRED](https://fred.stlouisfed.org/).
- `docs/` - report, presentation and contribution statement.
- `requirementss.txt` - required Python libraries.

## How to run

1. Download the repository and open its main folder in VS Code or Jupyter.
2. Install the required libraries:

   ```bash
   python -m pip install -r requirementss.txt
   ```

3. Open `Statistical_Analysis_Daunov.ipynb`. Its first code cell should contain `%run -i Market_Model_Sergeev.ipynb`.
4. Run all cells. Keep `QUICK = False` in the market model for the full experiment.

The results are automatically saved to `results_final/`.
