# Data Science Piscine - Module 4: The Future

Machine Learning Classification and Model Evaluation

## Overview

This module teaches predictive machine learning through practical exercises on a Star Wars themed dataset (Jedi vs Sith classification). You'll learn model evaluation, feature selection, and ensemble methods.

## Project Structure

```
ds-module4/
├── CLAUDE.md              # Guidance for Claude Code
├── README.md              # This file
├── en.subject.pdf         # Official exercise specifications
├── prompts.md             # Development notes
├── utils/                 # Provided datasets
│   ├── Train_knight.csv
│   ├── Test_knight.csv
│   ├── predictions.txt
│   └── truth.txt
├── ex00/                  # ⚠️ CRITICAL - Confusion Matrix
├── ex01/                  # Correlation Heatmap
├── ex02/                  # Variance Analysis (PCA)
├── ex03/                  # VIF Feature Selection
├── ex04/                  # Decision Tree/Random Forest (≥90% F1)
├── ex05/                  # K-Nearest Neighbors (≥92% F1)
└── ex06/                  # Voting Classifier (≥94% F1)
```

## Exercises

### Exercise 00: Confusion Matrix ⚠️ CRITICAL
**Directory**: `ex00/`
**File**: `Confusion_Matrix.ipynb`

Implement confusion matrix calculation from scratch with precision, recall, f1-score, and accuracy.

**Important**: If this exercise is wrong, the evaluation stops here!

**Run**:
```bash
cd ex00
jupyter notebook Confusion_Matrix.ipynb
```

---

### Exercise 01: Correlation Heatmap
**Directory**: `ex01/`
**File**: `Heatmap.ipynb`

Create a heatmap visualizing correlation coefficients between all features to understand multicollinearity.

**Run**:
```bash
cd ex01
jupyter notebook Heatmap.ipynb
```

---

### Exercise 02: Variance Analysis
**Directory**: `ex02/`
**File**: `variances.ipynb`

Calculate explained variance by principal components and determine how many components reach 90% threshold.

**Expected Results**:
- First component: ~45% variance
- Reaching 90%: ~7-8 components

**Run**:
```bash
cd ex02
jupyter notebook variances.ipynb
```

---

### Exercise 03: Feature Selection (VIF)
**Directory**: `ex03/`
**File**: `Feature_Selection.ipynb`

Use Variance Inflation Factor to detect and remove multicollinear features (keep VIF < 5).

**Outputs**:
- `selected_features.txt` - List of selected features
- `Train_knight_reduced.csv` - Reduced dataset

**Run**:
```bash
cd ex03
jupyter notebook Feature_Selection.ipynb
```

---

### Exercise 04: Decision Tree / Random Forest
**Directory**: `ex04/`
**File**: `Tree.ipynb`

Build a tree-based classifier with F1-score ≥ 90%.

**Requirements**:
- Input: `Train_knight.csv`, `Test_knight.csv`
- Output: `Tree.txt` (predictions)
- Visualize decision tree

**Run**:
```bash
cd ex04
jupyter notebook Tree.ipynb
```

---

### Exercise 05: K-Nearest Neighbors
**Directory**: `ex05/`
**File**: `KNN.ipynb`

Implement KNN classifier with k-value optimization, achieving F1-score ≥ 92%.

**Requirements**:
- Input: `Train_knight.csv`, `Test_knight.csv`
- Output: `KNN.txt` (predictions)
- Plot accuracy vs k-value graph

**Note**: Feature scaling is CRITICAL for KNN!

**Run**:
```bash
cd ex05
jupyter notebook KNN.ipynb
```

---

### Exercise 06: Voting Classifier
**Directory**: `ex06/`
**File**: `democracy.ipynb`

Combine 3 models (Random Forest + KNN + your choice) using voting, achieving F1-score ≥ 94%.

**Requirements**:
- Input: `Train_knight.csv`, `Test_knight.csv`
- Output: `Voting.txt` (predictions)
- Use soft voting for better performance

**Run**:
```bash
cd ex06
jupyter notebook democracy.ipynb
```

---

## Performance Requirements Summary

| Exercise | Model | Minimum F1-Score |
|----------|-------|------------------|
| Ex04 | Decision Tree/Random Forest | 90% |
| Ex05 | K-Nearest Neighbors | 92% |
| Ex06 | Voting Classifier | 94% |

## Quick Start

1. **Start with Exercise 00** (CRITICAL):
   ```bash
   cd ex00
   jupyter notebook Confusion_Matrix.ipynb
   ```

2. **Work through exercises in order** (01 → 02 → 03 → 04 → 05 → 06)

3. **Use selected features from Ex03** in Ex04-06 for better performance

4. **Validate predictions** using Ex00's confusion matrix implementation

## Key Concepts Taught

### Module Progression

1. **Evaluation** (Ex00): Understanding confusion matrices and classification metrics
2. **Analysis** (Ex01-02): Correlation and variance analysis
3. **Selection** (Ex03): Feature selection using VIF
4. **Modeling** (Ex04-05): Individual classification algorithms
5. **Ensemble** (Ex06): Combining models for better performance

### Learning Goals

- Model evaluation metrics (precision, recall, f1-score, accuracy)
- Multicollinearity detection and handling
- Dimensionality reduction concepts (PCA)
- Classification algorithms (Trees, KNN)
- Ensemble methods (Voting)
- Hyperparameter tuning
- Feature importance analysis

## Tips for Success

### Data Preprocessing
- Use the `Train_knight.csv` and `Validation_knight.csv` from Module 3
- Feature scaling is critical for KNN and Logistic Regression
- Tree-based models don't require scaling

### Feature Selection
- Run Ex03 to identify low-VIF features
- Use `selected_features.txt` in subsequent exercises
- This improves model performance and reduces overfitting

### Model Performance
- If results differ from examples: check data preprocessing from Module 3
- If F1-score is too low: verify feature scaling, try feature selection
- If overfitting: reduce model complexity, increase regularization
- If underfitting: increase model complexity, add features

### Validation
- Always validate predictions using Ex00's confusion matrix
- Compare against `utils/truth.txt` if available
- Check both F1-score and accuracy

## Common Issues and Solutions

### Issue: Ex00 predictions don't match expected output
**Solution**: Verify calculation formulas for precision, recall, f1-score

### Issue: Ex02 variance results differ significantly
**Solution**: Check data normalization/standardization from Module 3

### Issue: Ex04-06 F1-scores below requirements
**Solutions**:
- Use feature selection from Ex03
- Tune hyperparameters
- Verify feature scaling for KNN
- Try different model combinations

### Issue: KNN performance is poor
**Solution**: Ensure StandardScaler is applied (CRITICAL for KNN)

## Validation

To validate any model's predictions:

```python
# In Ex00 notebook
predictions_file = '../ex04/Tree.txt'  # or KNN.txt, Voting.txt
truth_file = '../utils/truth.txt'

confusion_matrix_report(predictions_file, truth_file)
```

## Technologies Used

- Python 3
- Jupyter Notebook
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- statsmodels (for VIF)

## Notes

- All notebooks are self-contained with explanations
- Each exercise builds on previous concepts
- Code is well-documented for learning
- Visualizations help understand the data and models

## Submission

Submit all exercises to your git repository:
```bash
git add ex00/ ex01/ ex02/ ex03/ ex04/ ex05/ ex06/
git commit -m "Complete Module 4: The Future"
git push
```

Ensure prediction files exist:
- `ex04/Tree.txt`
- `ex05/KNN.txt`
- `ex06/Voting.txt`

## Evaluation Checklist

- [ ] Ex00: Confusion matrix works correctly (CRITICAL)
- [ ] Ex01: Heatmap displays feature correlations
- [ ] Ex02: Variance graph shows cumulative explained variance
- [ ] Ex03: VIF reduction achieves all features < 5
- [ ] Ex04: Tree.txt exists, F1 ≥ 90%, tree visualization shown
- [ ] Ex05: KNN.txt exists, F1 ≥ 92%, k-value graph shown
- [ ] Ex06: Voting.txt exists, F1 ≥ 94%

## Good Luck! 🚀

This module will give you a solid foundation in machine learning classification and model evaluation - essential skills for any data scientist!
