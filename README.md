# Dota 2 Match Outcome Prediction

A machine learning project for predicting Dota 2 match outcomes using early gameplay data. This project employs CatBoost, Optuna for hyperparameter optimization, and advanced feature engineering techniques to achieve top 5% performance on competition leaderboards.

## Overview

This project implements a comprehensive machine learning pipeline for predicting Dota 2 match outcomes based on early gameplay data. The system processes 29K+ match records, employs sophisticated feature selection and StratifiedKFold cross-validation, and optimizes for ROC-AUC to handle imbalanced datasets effectively.

**Competition Performance**: Ranked in the top 5% of the competition leaderboard.

## Project Structure

```
Dota2-Match-Prediction/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── [notebook_file].ipynb    # Main implementation notebook
└── docs/
    └── [documentation].pdf      # Project documentation
```

## Key Features

- **Advanced ML Models**: CatBoost with Optuna hyperparameter optimization
- **Feature Engineering**: Comprehensive feature selection and engineering
- **Cross-Validation**: StratifiedKFold for balanced dataset handling
- **Performance Optimization**: ROC-AUC optimization for imbalanced datasets
- **Competition Ready**: Achieved top 5% ranking on leaderboard

## Technologies Used

- **CatBoost**: Gradient boosting framework for classification
- **Optuna**: Hyperparameter optimization framework
- **scikit-learn**: Machine learning utilities and evaluation metrics
- **Python**: Core programming language
- **Pandas/NumPy**: Data manipulation and numerical computing

## Installation

1. Clone the repository:
```bash
git clone https://github.com/aryamanjalali/dota2-match-prediction.git
cd dota2-match-prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook notebooks/[notebook_file].ipynb
```

2. Follow the notebook cells to:
   - Load and preprocess the data
   - Perform feature engineering
   - Train models with Optuna optimization
   - Evaluate performance
   - Generate predictions

## Results

- **Performance**: Top 5% ranking on competition leaderboard
- **Dataset**: 29K+ Dota 2 matches
- **Optimization**: ROC-AUC focused for imbalanced dataset handling
- **Validation**: StratifiedKFold cross-validation

## Author

**Aryaman Jalali**
- GitHub: [@aryamanjalali](https://github.com/aryamanjalali)
- LinkedIn: [aryamanjalali](https://www.linkedin.com/in/aryamanjalali/)
- Email: aryamanj@bu.edu

## License

This project is for educational and research purposes.

## Acknowledgments

- Dota 2 community and data providers
- Competition organizers
- Open-source ML community

