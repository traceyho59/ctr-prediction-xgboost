# Quick Start Guide

Get up and running with the CTR Prediction project in minutes!

## 🚀 Setup

### 1. Prerequisites
```r
# Install required R packages
install.packages(c(
  "xgboost",      # Gradient boosting
  "vtreat",       # Feature engineering
  "dplyr",        # Data manipulation
  "caret",        # Model training
  "ggplot2",      # Visualization
  "corrplot",     # Correlation plots
  "gridExtra"     # Multiple plots
))
```

### 2. Clone Repository
```bash
git clone https://github.com/yourusername/ctr-prediction-xgboost.git
cd ctr-prediction-xgboost
```

### 3. Prepare Data
Place your data files in the project directory:
- `analysis_data.csv` (training data)
- `scoring_data.csv` (test data)

## 📊 Running the Analysis

### Option 1: Run Final Model Only
```r
# Open R or RStudio
source("code/04_xgboost_final.R")
```

This will:
- ✅ Load and preprocess data
- ✅ Perform hyperparameter tuning
- ✅ Train the final XGBoost model
- ✅ Generate predictions
- ✅ Create submission file

**Expected Output:**
- Training RMSE: ~0.086
- Testing RMSE: ~0.059
- File: `xgboost_hyperparameter_tuned_submission.csv`

### Option 2: Generate Visualizations
```r
# Load data
analysis_data <- read.csv("analysis_data.csv")

# Source visualization script
source("code/visualizations.R")

# Generate all plots
generate_all_visualizations(analysis_data)
```

**Output Location:** `visualizations/` folder

### Option 3: Run Complete Analysis
```r
# Run all modeling approaches
source("code/full_project_code.R")
```

## 📁 Project Structure

```
ctr-prediction-xgboost/
│
├── code/
│   ├── 04_xgboost_final.R         # ⭐ Main model (start here)
│   ├── visualizations.R           # Generate all plots
│   └── full_project_code.R        # Complete analysis
│
├── docs/
│   ├── project_report.pdf         # Detailed report
│   ├── presentation_slides.pdf    # Project slides
│   └── IMPROVEMENTS.md            # Future enhancements
│
├── data/
│   └── README.md                  # Data documentation
│
└── README.md                      # Project overview
```

## 🎯 Common Tasks

### Task 1: Make Predictions on New Data
```r
# Load trained model (after running main script)
source("code/04_xgboost_final.R")

# Prepare new data
new_data <- read.csv("your_new_data.csv")

# Make predictions
new_predictions <- predict_ctr(new_data, xgb_model, treatment_plan)
```

### Task 2: Tune Different Hyperparameters
```r
# Edit the param_grid in code/04_xgboost_final.R
param_grid <- expand.grid(
  eta = c(0.001, 0.01, 0.05),           # Adjust these
  max_depth = c(5, 7, 10),              # Adjust these
  subsample = c(0.7, 0.9),
  colsample_bytree = c(0.7, 0.9)
)
```

### Task 3: Create Custom Visualizations
```r
# Source the visualization functions
source("code/visualizations.R")

# Use individual plotting functions
p1 <- plot_target_distribution(analysis_data)
p2 <- plot_model_comparison()

# Save custom plot
ggsave("my_custom_plot.png", p1, width = 10, height = 6)
```

## 🔧 Troubleshooting

### Issue: "Package not found"
```r
# Install missing packages
install.packages("package_name")
```

### Issue: "File not found"
Check that your data files are in the correct location:
```r
# Check current working directory
getwd()

# Set working directory if needed
setwd("path/to/ctr-prediction-xgboost")
```

### Issue: "Factor levels mismatch"
The vtreat package should handle this automatically. If issues persist:
```r
# Ensure vtreat is properly applied
treatment_plan <- designTreatmentsZ(
  dframe = train,
  varlist = names(train)[-which(names(train) == "CTR")]
)
```

### Issue: "Out of memory"
Reduce the hyperparameter grid size:
```r
# Smaller grid for faster training
param_grid <- expand.grid(
  eta = c(0.05, 0.1),           # Fewer options
  max_depth = c(6, 9),          # Fewer options
  subsample = c(0.8),
  colsample_bytree = c(0.8)
)
```

## 📈 Expected Results

### Model Performance
- **Final Test RMSE:** 0.059
- **Training RMSE:** 0.086
- **Runtime:** ~15-30 minutes (depends on grid size)

### Files Generated
1. `xgboost_hyperparameter_tuned_submission.csv` - Predictions
2. `feature_importance.csv` - Feature rankings
3. `visualizations/*.png` - All plots

## 🎓 Learning Resources

### Understanding the Code
- Start with `README.md` for project overview
- Read `docs/project_report.pdf` for detailed methodology
- Check `docs/IMPROVEMENTS.md` for enhancement ideas

### XGBoost Resources
- [Official Documentation](https://xgboost.readthedocs.io/)
- [Parameter Tuning Guide](https://xgboost.readthedocs.io/en/stable/parameter.html)

### vtreat Package
- [User Guide](https://winvector.github.io/vtreat/)
- [Tutorial](https://github.com/WinVector/vtreat)

## 💡 Tips for Success

1. **Start Small:** Run with a smaller hyperparameter grid first
2. **Check Data:** Always verify data structure before training
3. **Monitor Progress:** Watch console output during training
4. **Save Frequently:** Save model checkpoints during long runs
5. **Document Changes:** Keep notes on experiments

## 🤝 Contributing

Have improvements or found a bug?
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

- **Documentation:** Check the `docs/` folder
- **Issues:** Open a GitHub issue
- **Questions:** See the README or project report

---

**Ready to start?** Run this command:
```r
source("code/04_xgboost_final.R")
```

**Happy modeling! 🚀**
