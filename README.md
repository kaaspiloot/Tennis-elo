# Tennis match prediction with Elo ratings
Surface-specific Elo rating system and a logistic regression model in Python to predict ATP match outcomes, and compared its accuracy with bookmaker odds.

## Data
- Match results: Jeff Sackmann (Tennis Abstract), ATP main tour, 2010 onwards
- Bookmaker odds: tennis-data.co.uk, 2022 onwards

Data files are not included in this repository. Download them and place the match
files in "data/" and the odds files in "odds/".

## Method
1. Overall and surface-specific (hard, clay, grass) Elo ratings, updated match by match
   in date order (K = 48). Ratings are stored *before* each match to avoid leakage.
2. Logistic regression on the Elo difference, surface Elo difference and (log) ATP ranking difference.
3. Training on 2010-2021, testing on 2022 onwards. Player order is randomised.
4. Bookmaker probabilities are converted from odds, with the margin removed.

## Results

| Model | Log loss (lower is better) |
|---|---|
| Always 50% | 0.693 |
| Overall Elo | 0.6258 |
| + surface Elo | 0.6230 |
| + ranking | 0.6192 |

Comparison with bookmakers on 10,295 test matches with complete odds:

| Source | Log loss | Accuracy |
|---|---|---|
| This model | 0.6218 | 64.9% |
| Bookmaker average | 0.5904 | 67.7% |
| Pinnacle | 0.5896 | 67.5% |

The two tables use different sets of matches, so the model's log loss differs slightly (0.6192 vs 0.6218).
The model is well calibrated (see calibration plot in the notebook), but it does not beat the bookmakers. Adding the model to Pinnacle's probability in a regression gives no improvement (coefficient -0.19, p < 0.001), consistent with an efficient betting market.

## Limitations
- K was chosen using the test years, so the test results are slightly optimistic.
- No data on injuries, fitness, recent form or head-to-head.
- Odds margins are removed by simple normalisation.
- About 11.5% of test matches could not be matched to the odds files by player name.

## How to run
1. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Download the data files and place the match files in `data/` and the odds files in `odds/`.
3. Open `final_tennis_elo.ipynb` and run it from top to bottom.