# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **Data Science Piscine - Module 4: The Future**, a learning project focused on predictive machine learning models and classification algorithms. The module teaches foundational concepts in model evaluation, feature selection, and ensemble methods through practical exercises using a Star Wars themed dataset (Jedi vs Sith classification).

## Learning Objectives

This module is pedagogically structured to teach these concepts in sequence:

1. **Model Evaluation**: Understanding confusion matrices, precision, recall, f1-score
2. **Feature Analysis**: Correlation analysis via heatmaps, variance analysis, PCA concepts
3. **Multicollinearity Detection**: Variance Inflation Factor (VIF) for feature selection
4. **Classification Algorithms**: Decision Trees, Random Forests, K-Nearest Neighbors (KNN)
5. **Ensemble Methods**: Voting classifiers combining multiple models

## Project Structure

```
ds-module4/
├── en.subject.pdf          # Exercise specifications
├── prompts.md              # Development notes/prompts
├── utils/                  # Provided datasets and test files
│   ├── Train_knight.csv    # Training data (381 samples, 31 features)
│   ├── Test_knight.csv     # Test data for predictions
│   ├── predictions.txt     # Sample prediction format
│   └── truth.txt           # Ground truth labels
├── ex00/                   # Confusion Matrix implementation
├── ex01/                   # Correlation Heatmap
├── ex02/                   # Variance Analysis (PCA concepts)
├── ex03/                   # VIF Feature Selection
├── ex04/                   # Decision Tree/Random Forest
├── ex05/                   # K-Nearest Neighbors
└── ex06/                   # Voting Classifier (ensemble)
```

## Dataset Information

The Knights dataset contains 31 features representing various Force abilities and combat skills:
- **Target variable**: `knight` (binary: "Jedi" or "Sith")
- **Features**: Sensitivity, Hability, Strength, Power, Agility, Dexterity, Awareness, Prescience, Reactivity, Midi-chlorien, Slash, Push, Pull, Lightsaber, Survival, Repulse, Friendship, Blocking, Deflection, Mass, Recovery, Evade, Stims, Sprint, Combo, Delay, Attunement, Empowered, Burst, Grasping
- **Training set**: ~381 samples (from module 3 split)
- **Test set**: 100 samples for final predictions

Note: Students should have Training_knight.csv and Validation_knight.csv files from Module 3. These are used for model training and hyperparameter tuning.

## Exercise Requirements

### Ex00: Confusion Matrix (CRITICAL - blocks evaluation if wrong)
- **Directory**: `ex00/`
- **Files**: `Confusion_Matrix.*` (any extension)
- **Goal**: Implement confusion matrix calculation from scratch
- **Output**: Print precision, recall, f1-score per class, overall accuracy, and 2x2 confusion matrix
- **Restrictions**: Calculate metrics manually (no sklearn.metrics for calculations), only use libraries for visualization
- **Usage**: `./Confusion_Matrix.* predictions.txt truth.txt`
- **Important**: This exercise is foundational and reused later. If incorrect, evaluation stops.

### Ex01: Correlation Heatmap
- **Directory**: `ex01/`
- **Files**: `Heatmap.*`
- **Goal**: Visualize correlation coefficients between all features
- **Concept**: Understanding multicollinearity through correlation analysis
- **Restrictions**: All libraries allowed

### Ex02: Variance Analysis
- **Directory**: `ex02/`
- **Files**: `variances.*`
- **Goal**: Calculate individual and cumulative variance explained by each feature (PCA concept)
- **Output**:
  - Individual variances as percentages
  - Cumulative variance percentages
  - Graph showing explained variance curve to determine how many components reach 90% threshold
- **Concept**: Dimensionality reduction and feature importance
- **Note**: Results should align with examples in subject (first component ~45%, 90% reached around 7-8 components)

### Ex03: Feature Selection via VIF
- **Directory**: `ex03/`
- **Files**: `Feature_Selection.*`
- **Goal**: Detect and remove multicollinear features using Variance Inflation Factor
- **Process**:
  1. Calculate VIF for all features
  2. Iteratively remove features with VIF > 5
  3. Display final feature set with VIF < 5
- **Output**: VIF and Tolerance values for each feature
- **Concept**: Preparing clean feature sets for modeling

### Ex04: Decision Tree / Random Forest
- **Directory**: `ex04/`
- **Files**: `Tree.*`
- **Goal**: Build a tree-based classifier
- **Requirements**:
  - F1-score ≥ 90%
  - Visualize the decision tree
  - Generate predictions file: `Tree.txt`
- **Usage**: `./Tree.* Train_knight.csv Test_knight.csv`
- **Output**: One prediction per line (format: "Jedi" or "Sith")

### Ex05: K-Nearest Neighbors
- **Directory**: `ex05/`
- **Files**: `KNN.*`
- **Goal**: Implement KNN classifier with k-value optimization
- **Requirements**:
  - F1-score ≥ 92%
  - Plot accuracy vs k-value to find optimal k
  - Use Validation_knight.csv for k-value tuning
  - Generate predictions file: `KNN.txt`
- **Usage**: `./KNN.* Train_knight.csv Test_knight.csv`
- **Note**: May require data preprocessing from previous modules (normalization, scaling)

### Ex06: Voting Classifier (Ensemble)
- **Directory**: `ex06/`
- **Files**: `democracy.*`
- **Goal**: Combine three models using a voting classifier
- **Models**: Decision Tree/Random Forest (ex04) + KNN (ex05) + one model of your choice (e.g., Logistic Regression, SVM)
- **Requirements**:
  - F1-score ≥ 94%
  - Generate predictions file: `Voting.txt`
- **Usage**: `./democracy.* Train_knight.csv Test_knight.csv`
- **Concept**: Ensemble methods improve prediction accuracy by combining multiple models

## Development Guidelines

### Tool/Language Choice
- **Free choice**: Python (recommended), Julia, R, or any other language
- **Common tools**: Jupyter Notebook, Python with pandas/numpy/sklearn/matplotlib

### Implementation Philosophy
- **Mandatory manual calculations**: Ex00 (confusion matrix metrics)
- **Understanding over automation**: Must understand concepts, not just call library functions
- **Code reuse**: Ex00 will be reused for later exercises (validate all subsequent models)
- **Data preprocessing**: May need techniques from Module 3 (normalization, standardization, handling outliers)

### Performance Requirements
- Ex04: ≥90% f1-score (Tree-based)
- Ex05: ≥92% f1-score (KNN)
- Ex06: ≥94% f1-score (Voting ensemble)

Note: If results diverge significantly from examples, revisit data preprocessing from Module 3.

### Prediction File Format
All model exercises (ex04, ex05, ex06) must output predictions in this format:
```
Jedi
Sith
Jedi
...
```
- One prediction per line
- Exactly "Jedi" or "Sith" (case-sensitive)
- 100 predictions total (matching Test_knight.csv)
- Same format as `utils/predictions.txt` and `utils/truth.txt`

## Testing and Validation

### Model Evaluation Workflow
1. Train model on `Train_knight.csv`
2. Tune hyperparameters using `Validation_knight.csv` (from Module 3)
3. Generate predictions on `Test_knight.csv`
4. Validate predictions using Ex00 confusion matrix implementation
5. Ensure f1-score meets minimum threshold

### Debugging Tips
- If convergence issues occur: Check data preprocessing (scaling, normalization)
- If VIF values are too high: Iteratively remove highest VIF features
- If model performance is poor: Consider feature selection results from ex03
- If variance analysis differs from examples: Verify data preprocessing matches Module 3

## Key Concepts (Pedagogical Focus)

This module teaches these machine learning concepts:

1. **Evaluation Metrics**: Precision, recall, f1-score, accuracy, confusion matrix interpretation
2. **Feature Engineering**: Correlation analysis, variance explained, multicollinearity detection
3. **Feature Selection**: VIF-based feature removal to reduce redundancy
4. **Supervised Learning**: Classification with multiple algorithm types
5. **Ensemble Methods**: Voting classifiers to combine model strengths
6. **Hyperparameter Tuning**: K-value optimization for KNN
7. **Model Comparison**: Understanding trade-offs between different algorithms

## Common Commands

### Running Exercises
```bash
# Ex00: Confusion Matrix
python ex00/Confusion_Matrix.py utils/predictions.txt utils/truth.txt

# Ex01: Heatmap (typically Jupyter notebook or standalone script)
jupyter notebook ex01/Heatmap.ipynb
# OR
python ex01/Heatmap.py

# Ex02: Variance Analysis
python ex02/variances.py

# Ex03: Feature Selection
python ex03/Feature_Selection.py

# Ex04: Decision Tree/Random Forest
python ex04/Tree.py utils/Train_knight.csv utils/Test_knight.csv

# Ex05: KNN
python ex05/KNN.py utils/Train_knight.csv utils/Test_knight.csv

# Ex06: Voting Classifier
python ex06/democracy.py utils/Train_knight.csv utils/Test_knight.csv
```

### Validation
```bash
# Validate any model's predictions using Ex00
python ex00/Confusion_Matrix.py <model_output>.txt utils/truth.txt
```

## Important Notes

- **Ex00 is critical**: If wrong, peer evaluation stops immediately
- **File naming**: Must match exactly (e.g., `Confusion_Matrix.*`, `Tree.*`, `KNN.*`)
- **Directory structure**: Each exercise in its own `exXX/` directory
- **Reproducibility**: Code should run on evaluator's machine
- **No crashes**: Programs must not segfault or crash unexpectedly
- **Understanding required**: Evaluators will ask conceptual questions about your implementations
