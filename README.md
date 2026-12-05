# AI_research_project

## Abstract

This project evaluates automated tabular classification on the UCI Chess King-Rook vs. King-Pawn (kr-vs-kp) endgame dataset (3,196 board positions across 35 board-state attributes) using the object-oriented API of PyCaret 4.0.0a8. After fitting a ClassificationExperiment (2,237 training rows and 959 held-out test rows), I compared Logistic Regression (lr), Decision Tree (dt), and Random Forest (rf) via cross-validation, attempted hyperparameter tuning on the top model, generated test-set predictions, persisted the resulting scikit-learn Pipeline, and inspected the typed execution event stream. Across the baseline candidate models, Random Forest (rf) achieved the strongest cross-validation performance with 0.9741 Accuracy, 0.9958 AUC, and 0.9754 F1 (closely followed by Decision Tree at 0.9736 Accuracy and 0.9748 F1, and Logistic Regression at 0.9468 Accuracy and 0.9491 F1).

https://www.youtube.com/live/rsNNEqQlxGo
