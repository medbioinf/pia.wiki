human readable name    | short                  | explanation
-----------------------|------------------------|-------------------
Additive Scoring       | scoring_additive       | Sums up the scores of PSMs for the protein score. Usable when scores (instead of properties/e-values) are used, like Mascot ion score, SEQUEST XCorr
Multiplicative Scoring | scoring_multiplicative | Multiplies the scores of PSMs for the protein score. Usable when properties/e-values (instead of scores) are used, like Mascot or X!Tandem expect value orthe FDR Score
Geometric Mean Scoring | geometric_mean_scoring | Calculates the geometric mean of the PSMs' scores for the protein score. Usable when properties/e-values (instead of scores) are used.