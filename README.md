# Titanic – Survival Prediction

Predicting which passengers survived the Titanic disaster ([Kaggle: Titanic – Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)).

**Best Kaggle score: 0.80143** (335 of 418 test passengers correct), reached with a family-group rule that beat every machine learning model I tried.

## Results

| Version | Approach | Kaggle score | Correct (of 418) |
|---|---|---|---|
| v1 | Random Forest, 4 basic features (Pclass, Sex, SibSp, Parch) | 0.77511 | 324 |
| v2 | Gradient Boosting + engineered features (title, family size, cabin, imputed age, fare) | 0.76315 | 319 |
| **v3** | **Woman-child-group rule (family survival)** | **0.80143** | **335** |

## What I learned

**More features made the score worse.** v2 used a stronger model and more features, yet scored lower on Kaggle than v1. With only 891 training passengers, the extra features let the model fit noise in the training data instead of patterns that generalise (overfitting).

**Domain insight beat model tuning.** During the evacuation, women and children boarded the lifeboats by family, so within a family the women and children usually shared one fate: they all survived or all died. v3 uses that directly:

1. Start from the gender rule: women survive, men don't.
2. A boy (title "Master") is predicted to survive if all the women and children of his family in the training data survived.
3. A woman is predicted to die if all the women and children of her family in the training data died.

Families are identified by surname + class + ticket + fare + port of embarkation. Passengers with another surname who share the family's ticket (nannies, relatives) are attached to the same group. This gives 80 woman-child groups.

## Validation

Each training passenger is judged only on what happened to the *other* members of their family, so the check never uses their own outcome.

| Model | Accuracy on the training set |
|---|---|
| Gender rule | 0.7868 |
| Woman-child-group rule | **0.8462** |

On the test set, the rule changes 17 predictions compared with the gender rule: 8 boys switched to "survived" and 9 women switched to "died".

## Next steps

- Keep the family rule, and add a small ML model only for passengers who are not in a family group (solo travellers).

## Repository

- `titanic-first-model.ipynb`: the notebook, committed automatically from Kaggle each time a version is saved. Earlier versions (v1, v2) are in the commit history.

## Tools

Python · pandas · scikit-learn · Kaggle Notebooks

## Credits

The woman-child-group idea was popularised on Kaggle by Chris Deotte's notebook *Titanic using Name only*.
