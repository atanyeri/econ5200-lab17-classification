# Classification: Ranking Is Not Calibration

## Objective

I tested whether a loan model's predicted default probabilities can be used as numbers, and not just to rank loans, and repaired them where they could not.

## Methodology

- Simulated 8,000 loans with six features and a known logistic default model (13.3% default), and held out 30% as a test set.
- Fitted a logistic regression and a random forest, and compared them on AUC (ranking) and the Brier score (probability quality).
- Read a reliability diagram and counted the predictions in each tenth of [0, 1] to see where each model's probabilities fall.
- Grew the forest again on a balanced sample (every default and an equal number of repaid loans) and compared its mean predicted probability with the true default rate.
- Split the test rows into calibration and evaluation halves, fitted Platt scaling and isotonic regression on the calibration half, and scored them on the evaluation half.
- Applied the cost-minimising threshold t = 1/9 (a missed default costs 8 times a false alarm) to the raw and repaired probabilities, and priced each per 1,000 decisions.
- Searched for a threshold suited to the raw scores on the calibration rows and checked it on the evaluation rows.
- Wrote my own expected calibration error with equal-width bins, and shipped a module that reports discrimination and calibration separately.

## Key Findings

- The logistic regression and the random forest had AUCs of 0.8389 and 0.8232, but the forest's predictions never went above 0.735. Averaging shallow trees pulls extreme probabilities toward the middle.
- Squaring the forest's probabilities left the AUC unchanged and made the Brier score worse. AUC sees only the order of the predictions, not their size.
- The balanced forest kept its ranking (AUC 0.8249) but predicted a mean default rate of 38.8% against a true rate of 13.3%.
- Platt scaling fitted on held-out rows cut the balanced forest's Brier score from 0.1710 to 0.0930 with AUC unchanged. On the original forest, which was already close to calibrated, the repair made the Brier score slightly worse.
- At t = 1/9, the raw balanced probabilities cost 791.7 per 1,000 decisions against 508.3 after Platt scaling. A threshold searched on the raw scores could recover the decision, but not the probabilities needed for pricing or expected loss.
- My expected calibration error was 0.2613 on the raw balanced probabilities and 0.0242 after Platt scaling.
