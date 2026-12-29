# Predicting Top-10 Finishers at the 2022 Masters

Can a player's season stats and Augusta history predict who finishes in the top 10 at the Masters? This project trains on Masters fields from 2004 to 2021 and tests on the 2022 tournament.

## Result

Five of the model's ten highest-ranked players finished in the top 10. Picking ten players at random would get about one.

| Model's top 10 | 2022 finish |
|---|---|
| Justin Thomas | **T8** |
| Jon Rahm | T27 |
| Will Zalatoris | **T6** |
| Cameron Smith | **T3** |
| Matt Fitzpatrick | T14 |
| Luke List | Cut |
| Scottie Scheffler | **1** |
| Xander Schauffele | Cut |
| Collin Morikawa | **5** |
| Jordan Spieth | Cut |


## Data

- **PGA Tour season stats:** 1,675 player-seasons from [Sam Greene's GitHub](https://github.com/samegreene55/masters-machine-learning)
- **Masters results:** ESPN leaderboards, pulled with the `golfastr` R package
- The 2020 Masters is excluded because it was played in November

The stats files are not included here. To run the code, download them from the source above and update the file paths in the "Merge data" section.

## Approach

Three approaches were compared, each judged by how many of its ten highest-ranked players finished in the top 10:

| Approach | Correct in top 10 |
|---|---|
| Penalized logistic regression: top-10 finish, yes or no | **5** |
| Penalized linear regression: average score per round | 4 |
| Two-stage: predict who makes the cut, then their total score | 4 |

- Built Masters history features: past starts, top-10s, cut rate, and a first-timer flag
- Imputed missing stats, mostly for amateurs and players with few PGA Tour events
- Used SMOTE to handle class imbalance, since only about 11% of players finish in the top 10
- Tuned with 10-fold cross-validation, repeated 5 times


## Files

- `Final_Project_6302_Final_.qmd`: data preparation, modeling and evaluation
- `STAT_6302_Final_Project.pdf`: full paper

## Tools

R, tidymodels, glmnet, themis, probably, golfastr
