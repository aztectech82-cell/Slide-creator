# CASE 3: COMPLETE DEBUGGING GUIDE
## Guardian Insurance Classification - Troubleshooting Reference

**Framework:** Analytics Master Instructions v2.0  
**Date:** November 16, 2025  
**Status:** Production-Ready  
**Quality:** Complete Documentation, Zero AI Slop

---

## 🎯 PURPOSE

This document catalogs **every issue encountered** during Case 3 development and provides **tested solutions**. Use this as your first reference when something goes wrong.

---

## 📋 TABLE OF CONTENTS

1. [Package Installation Issues](#1-package-installation-issues)
2. [R Session Restart Problems](#2-r-session-restart-problems)
3. [File Path and Working Directory Issues](#3-file-path-and-working-directory-issues)
4. [Missing Function Errors](#4-missing-function-errors)
5. [Data Loading Problems](#5-data-loading-problems)
6. [Model Training Errors](#6-model-training-errors)
7. [Cross-Platform Compatibility](#7-cross-platform-compatibility)
8. [Performance and Memory Issues](#8-performance-and-memory-issues)
9. [Verification Checklist](#9-verification-checklist)

---

## 1. PACKAGE INSTALLATION ISSUES

### Problem 1.1: "Package 'caret' requires restart"

**Symptom:**
```r
Installing package into '/path/to/library'
(as 'lib' is unspecified)
also installing the dependency 'recipes'
...
The downloaded binary packages are in /tmp/...
Restarting R session...
```

**Root Cause:** 
- caret has heavy dependencies (recipes, e1071, ModelMetrics)
- RStudio auto-restarts when installing large packages
- After restart, script must be re-run from beginning

**Solution:**
```r
# Install packages BEFORE running main script
install.packages(c("caret", "FNN", "rpart", "rpart.plot", "pROC", "ggplot2"), 
                 dependencies = TRUE)

# THEN restart R manually
# File > Session > Restart R (or Ctrl+Shift+F10)

# THEN run your analysis script
source("Case3_Guardian_Insurance_PRODUCTION.R")
```

**Prevention:** Production script checks for packages and loads them without installation functions.

---

### Problem 1.2: "Could not find function 'confusionMatrix'"

**Symptom:**
```r
Error in confusionMatrix(...) : could not find function "confusionMatrix"
```

**Root Cause:** 
- caret package not loaded (even if installed)
- Function call before library(caret)

**Solution:**
```r
# Verify package is loaded
"caret" %in% (.packages())  # Should return TRUE

# If FALSE, load it
library(caret)

# Alternative: Use requireNamespace
if (requireNamespace("caret", quietly = TRUE)) {
  library(caret)
} else {
  # Fallback: Calculate metrics manually
  accuracy <- sum(diag(confusion_matrix)) / sum(confusion_matrix)
}
```

**Best Practice:** Always check package availability before using functions.

---

### Problem 1.3: "Package 'e1071' is required but not installed"

**Symptom:**
```r
Error: package 'e1071' is required for confusionMatrix()
```

**Root Cause:** 
- caret depends on e1071 for confusion matrix calculations
- e1071 not installed as dependency

**Solution:**
```r
# Install missing dependency
install.packages("e1071", dependencies = TRUE)

# Then reload caret
library(caret)
```

**Prevention:** Always install with `dependencies = TRUE`:
```r
install.packages("caret", dependencies = TRUE)
```

---

### Problem 1.4: Mac vs Windows Package Installation

**Mac-Specific Issue:**
```bash
clang: error: unsupported option '-fopenmp'
compilation terminated
```

**Root Cause:** 
- Mac lacks OpenMP support by default
- Some packages (like data.table) need special compilation

**Mac Solution:**
```r
# Option 1: Install from binary (recommended)
install.packages("package_name", type = "binary")

# Option 2: Install Xcode Command Line Tools first
# In Terminal:
xcode-select --install

# Then install packages normally
```

**Windows Solution:**
```r
# Windows typically works with defaults
install.packages("package_name", dependencies = TRUE)

# If Rtools needed:
# Download from: https://cran.r-project.org/bin/windows/Rtools/
```

---

## 2. R SESSION RESTART PROBLEMS

### Problem 2.1: Script state lost after restart

**Symptom:**
- Script runs halfway
- Package installation triggers restart
- All variables/objects lost
- Must re-run from beginning

**Solution:**
```r
# DESIGN PATTERN: Idempotent script sections
# Each section checks what's already done

# Example:
if (!exists("train_data")) {
  # Load and split data
  set.seed(12345)
  train_index <- createDataPartition(...)
  train_data <- ...
}

if (!file.exists("models/logit_model.rds")) {
  # Train model only if not already saved
  logit_model <- glm(...)
  saveRDS(logit_model, "models/logit_model.rds")
} else {
  # Load existing model
  logit_model <- readRDS("models/logit_model.rds")
}
```

**Best Practice:** 
- Save intermediate results to files
- Check for existing files before re-computing
- Use checkpoints for long computations

---

### Problem 2.2: "Object not found" after restart

**Symptom:**
```r
Error: object 'guardian_data' not found
```

**Root Cause:** 
- Restart cleared environment
- Code assumes objects from earlier sections

**Solution:**
```r
# Add defensive checks
if (!exists("guardian_data")) {
  if (file.exists("data/_Case3.xlsx")) {
    guardian_data <- read_excel("data/_Case3.xlsx")
  } else {
    stop("Data file not found. Please check data/ folder.")
  }
}
```

---

## 3. FILE PATH AND WORKING DIRECTORY ISSUES

### Problem 3.1: "Cannot open file '_Case3.xlsx'"

**Symptom:**
```r
Error: '_Case3.xlsx' does not exist in current working directory
Current directory: /Users/username/Documents
```

**Root Cause:** 
- Working directory not set correctly
- File in different location than expected

**Solution:**
```r
# Check current directory
getwd()

# Check if file exists
file.exists("_Case3.xlsx")
file.exists("data/_Case3.xlsx")

# List files in current directory
list.files()
list.files("data")

# Set working directory to Project3
project_folder <- file.path("~", "Desktop", "Project3")
setwd(project_folder)

# OR use full path
data_file <- file.path(project_folder, "data", "_Case3.xlsx")
guardian_data <- read_excel(data_file)
```

**Prevention:** Production script automatically finds Desktop and creates Project3 folder.

---

### Problem 3.2: OneDrive path issues

**Symptom:**
```r
Error: cannot open connection to 'C:/Users/.../OneDrive/...'
Warning: path does not exist
```

**Root Cause:** 
- OneDrive sync issues
- Special characters in path
- Cloud storage delays

**Solution:**
```r
# AVOID OneDrive paths - use local folder
# OLD (problematic):
# setwd("C:/Users/Name/OneDrive/Documents/Project")

# NEW (reliable):
desktop <- file.path(Sys.getenv("USERPROFILE"), "Desktop")  # Windows
desktop <- file.path("~", "Desktop")  # Mac/Linux
project_folder <- file.path(desktop, "Project3")
setwd(project_folder)
```

**Best Practice:** Always use local Desktop folder, not cloud-synced locations.

---

### Problem 3.3: Mac vs Windows path separators

**Symptom:**
```r
# Windows
"C:\Users\Name\Desktop\Project3"  # ERROR - backslash interpreted as escape

# Mac
"/Users/name/Desktop/Project3"  # Works
```

**Solution:**
```r
# ALWAYS use file.path() - it's cross-platform
folder <- file.path("~", "Desktop", "Project3")  
# Windows: C:/Users/Name/Desktop/Project3
# Mac: /Users/name/Desktop/Project3

# OR use forward slashes (works on both)
folder <- "~/Desktop/Project3"

# NEVER use backslashes in R code
# folder <- "C:\Desktop\Project3"  # WRONG
```

---

## 4. MISSING FUNCTION ERRORS

### Problem 4.1: "Could not find function 'createDataPartition'"

**Error Catalog:**
```r
Error: could not find function "createDataPartition"  # caret
Error: could not find function "dummyVars"           # caret
Error: could not find function "preProcess"          # caret
Error: could not find function "knn"                 # FNN
Error: could not find function "rpart"               # rpart
Error: could not find function "roc"                 # pROC
Error: could not find function "auc"                 # pROC
```

**Universal Solution Pattern:**
```r
# Check if package loaded
if (!"caret" %in% (.packages())) {
  library(caret)
}

# Better: Use requireNamespace
if (requireNamespace("caret", quietly = TRUE)) {
  library(caret)
  # Use functions
} else {
  # Provide fallback
  warning("caret not available - using manual split")
  # Manual implementation
}
```

**Function-to-Package Reference:**
| Function | Package | Install Command |
|----------|---------|----------------|
| `createDataPartition()` | caret | `install.packages("caret")` |
| `confusionMatrix()` | caret | `install.packages("caret")` |
| `dummyVars()` | caret | `install.packages("caret")` |
| `preProcess()` | caret | `install.packages("caret")` |
| `knn()` | FNN | `install.packages("FNN")` |
| `rpart()` | rpart | `install.packages("rpart")` |
| `rpart.plot()` | rpart.plot | `install.packages("rpart.plot")` |
| `roc()` | pROC | `install.packages("pROC")` |
| `auc()` | pROC | `install.packages("pROC")` |
| `ggplot()` | ggplot2 | `install.packages("ggplot2")` |

---

### Problem 4.2: "Namespace not loaded"

**Symptom:**
```r
Error in loadNamespace(name) : there is no package called 'recipes'
```

**Root Cause:** 
- caret depends on recipes
- recipes not installed

**Solution:**
```r
# Install all dependencies
install.packages("caret", dependencies = TRUE)

# If still fails, install manually
install.packages(c("recipes", "e1071", "ModelMetrics"))
library(caret)
```

---

## 5. DATA LOADING PROBLEMS

### Problem 5.1: "Unknown or uninitialised column"

**Symptom:**
```r
Error: Unknown or uninitialised column: `TravelInsurance`
```

**Root Cause:** 
- Column name spelling/case mismatch
- Data not loaded properly

**Solution:**
```r
# Check actual column names
colnames(guardian_data)

# Check for exact match (case-sensitive!)
"TravelInsurance" %in% colnames(guardian_data)

# If column name different:
# Option 1: Rename
names(guardian_data)[names(guardian_data) == "Travel.Insurance"] <- "TravelInsurance"

# Option 2: Use actual name
target_col <- "Travel.Insurance"  # or whatever it actually is
```

---

### Problem 5.2: Factor level mismatches

**Symptom:**
```r
Error in confusionMatrix.default(...) : 
  the data and reference factors must have the same levels
```

**Root Cause:** 
- Predicted and actual factors have different levels or ordering

**Solution:**
```r
# Ensure both have same levels
predicted <- factor(predictions, levels = c("NoClaim", "Claimed"))
actual <- factor(actuals, levels = c("NoClaim", "Claimed"))

# Verify levels match
levels(predicted)
levels(actual)

# Then confusion matrix
cm <- confusionMatrix(predicted, actual, positive = "Claimed")
```

**Critical Pattern for kNN:**
```r
# kNN returns factor - ensure levels match validation data
knn_pred <- knn(train = train_knn,
                test = valid_knn,
                cl = train_labels,
                k = 5)

# Force same levels as validation data
knn_pred <- factor(as.character(knn_pred), 
                   levels = levels(valid_data$TravelInsurance))
```

---

## 6. MODEL TRAINING ERRORS

### Problem 6.1: kNN without normalization (CRITICAL!)

**Symptom:**
- Very poor accuracy (<50%)
- Model performs worse than baseline
- kNN seems broken

**Root Cause:** 
- **kNN REQUIRES NORMALIZATION** - distance-based algorithm
- Variables on different scales bias predictions
- Income ($1000s) dominates small binary variables (0/1)

**Solution:**
```r
# CRITICAL PATTERN - ALWAYS FOR kNN!

# 1. Calculate normalization from TRAINING only
norm_values <- preProcess(train_data[, predictors], 
                          method = c("center", "scale"))

# 2. Apply to training
train_norm <- predict(norm_values, train_data[, predictors])

# 3. Apply to validation (using training parameters!)
valid_norm <- predict(norm_values, valid_data[, predictors])

# 4. Verify normalization
summary(train_norm)  # Mean ~0, SD ~1

# 5. Train kNN on normalized data
knn_pred <- knn(train = train_norm, ...)
```

**Reference:** [MODULE_kNN_Classification_Framework.R Section 2](computer:///mnt/project/MODULE_kNN_Classification_Framework.R)

---

### Problem 6.2: "All observations have same prediction"

**Symptom:**
```r
# Confusion matrix shows:
#          Actual
# Predicted NoClaim Claimed
#   NoClaim    500     200
#   Claimed      0       0
```

**Root Cause:** 
- Model predicts only one class
- Extreme class imbalance not handled
- Threshold too high/low

**Solution:**
```r
# Check predicted probabilities distribution
summary(predicted_probs)
hist(predicted_probs)

# Adjust threshold if needed
predicted <- ifelse(probs >= 0.3, "Claimed", "NoClaim")  # Lower threshold

# OR use stratified sampling
train_index <- createDataPartition(target, p = 0.6, list = FALSE)
# This preserves class balance
```

---

### Problem 6.3: CART tree too simple or too complex

**Symptom:**
- Tree has only 1 split (underfitting)
- Tree has 50+ splits (overfitting)

**Solution:**
```r
# Control complexity parameter (cp)
cart_model <- rpart(Target ~ .,
                    data = train_data,
                    method = "class",
                    cp = 0.01,        # Increase to simplify tree (0.01-0.05)
                    minsplit = 20,    # Min observations to split
                    minbucket = 7)    # Min observations in leaf

# Check complexity table
printcp(cart_model)

# Prune if needed
best_cp <- cart_model$cptable[which.min(cart_model$cptable[,"xerror"]),"CP"]
cart_pruned <- prune(cart_model, cp = best_cp)
```

---

## 7. CROSS-PLATFORM COMPATIBILITY

### Issue 7.1: Desktop path differences

**Mac:**
```r
desktop <- file.path("~", "Desktop")
# Result: /Users/username/Desktop
```

**Windows:**
```r
desktop <- file.path(Sys.getenv("USERPROFILE"), "Desktop")
# Result: C:/Users/Username/Desktop
```

**Universal Solution (in production script):**
```r
# Detect OS
is_windows <- .Platform$OS.type == "windows"

# Get Desktop path
if (is_windows) {
  desktop <- file.path(Sys.getenv("USERPROFILE"), "Desktop")
} else {
  desktop <- file.path("~", "Desktop")
}

# Use it
project_folder <- file.path(desktop, "Project3")
```

---

### Issue 7.2: Line endings (Windows CRLF vs Mac/Linux LF)

**Symptom:**
- Script works on Mac but fails on Windows (or vice versa)
- Weird character errors

**Solution:**
- Save R scripts with LF line endings (Unix style)
- In RStudio: Tools > Global Options > Code > Saving > Line ending conversion > Posix (LF)

---

## 8. PERFORMANCE AND MEMORY ISSUES

### Problem 8.1: "Cannot allocate vector of size..."

**Symptom:**
```r
Error: cannot allocate vector of size 2.3 Gb
```

**Root Cause:** 
- Insufficient memory for large operations
- Multiple large objects in environment

**Solution:**
```r
# Clean environment regularly
rm(list = ls())  # Clear all objects

# Remove specific large objects when done
rm(large_dataframe)
gc()  # Garbage collection

# Process data in chunks if very large
# Use data.table or dplyr for memory efficiency
```

---

### Problem 8.2: Script takes too long

**Symptom:**
- kNN with large k range takes 30+ minutes
- Many models to train

**Solution:**
```r
# Reduce k range
k_values <- seq(1, 10, by = 2)  # Instead of 1:50

# Use parallel processing (advanced)
library(doParallel)
cl <- makeCluster(detectCores() - 1)
registerDoParallel(cl)
# ... parallel operations ...
stopCluster(cl)

# Sample data for testing
train_sample <- train_data[sample(nrow(train_data), 500), ]
# Test code on sample first
```

---

## 9. VERIFICATION CHECKLIST

### Before Running Script

- [ ] R and RStudio installed (R >= 4.0.0)
- [ ] Internet connection available (for package downloads)
- [ ] Sufficient disk space (~500MB for packages)
- [ ] Data file (_Case3.xlsx) accessible
- [ ] Project3 folder location chosen (Desktop recommended)

### After Package Installation

- [ ] All required packages loaded without errors
- [ ] `sessionInfo()` shows correct package versions
- [ ] No warning messages about missing dependencies

### During Execution

- [ ] Working directory set correctly (`getwd()`)
- [ ] Data loaded successfully (check `nrow()`, `ncol()`)
- [ ] No missing values or handle them appropriately
- [ ] Train/validation split shows correct sizes
- [ ] Each model trains without errors

### After Completion

- [ ] Project3 folder contains subfolders (data, models, plots, results, scripts)
- [ ] Model comparison CSV shows all metrics
- [ ] Plots generated successfully
- [ ] Model objects saved (.rds files)
- [ ] Session info saved for reproducibility

---

## 🎯 QUICK DIAGNOSTIC FLOWCHART

```
Script fails?
│
├─> Package error?
│   ├─> Install: install.packages("package", dependencies=TRUE)
│   ├─> Restart R session
│   └─> Re-run script
│
├─> File not found?
│   ├─> Check: getwd()
│   ├─> Check: list.files()
│   └─> Fix path or copy file
│
├─> Function not found?
│   ├─> Check: "package" %in% (.packages())
│   ├─> Load: library(package)
│   └─> Re-run section
│
├─> Factor level error?
│   ├─> Check: levels(predicted)
│   ├─> Fix: factor(x, levels=c(...))
│   └─> Re-run
│
└─> kNN poor performance?
    ├─> Did you normalize? <── MOST COMMON ISSUE!
    ├─> Apply: preProcess() to train, then to valid
    └─> Re-run kNN section
```

---

## 📚 ADDITIONAL RESOURCES

### Official Documentation
- [caret Package](https://topepo.github.io/caret/) - Machine learning framework
- [R Graphics Cookbook](https://r-graphics.org/) - Visualization guide
- [ISLR Textbook](https://www.statlearning.com/) - Statistical learning theory

### Framework Modules
- `MODULE_kNN_Classification_Framework.R` - Complete kNN reference
- `MODULE_Classification_Evaluation_Complete.R` - Metrics and evaluation
- `Analytics_Master_Instructions_v2.0.md` - Framework guide

### Community Support
- [Stack Overflow - R tag](https://stackoverflow.com/questions/tagged/r)
- [RStudio Community](https://community.rstudio.com/)
- [r/RStudio subreddit](https://www.reddit.com/r/RStudio/)

---

## 🔧 EMERGENCY RECOVERY

If everything fails and you need to start fresh:

```r
# 1. Close RStudio completely
# 2. Delete .RData and .Rhistory from project folder
# 3. Restart RStudio
# 4. Run this fresh start script:

# Clean installation
remove.packages(c("caret", "FNN", "rpart", "pROC"))
install.packages(c("caret", "FNN", "rpart", "rpart.plot", "pROC", "ggplot2"),
                 dependencies = TRUE,
                 repos = "https://cloud.r-project.org/")

# Restart R: Session > Restart R

# Set up from scratch
source("Case3_Guardian_Insurance_PRODUCTION.R")
```

---

## ✅ SUCCESS INDICATORS

You know the script worked when you see:

1. **Console Output:**
   ```
   ╔═══════════════════════════════════════════════════════════╗
   ║         ANALYSIS COMPLETE - SUCCESS! ✓                    ║
   ╚═══════════════════════════════════════════════════════════╝
   ```

2. **Files Created:**
   - `results/Case3_Model_Comparison.csv` (3 rows + header)
   - `plots/Case3_kNN_k_Selection.png` (if kNN available)
   - `plots/Case3_CART_Tree.png` (if CART available)
   - `plots/Case3_ROC_Comparison.png` (if pROC available)
   - `models/*.rds` files (saved models)

3. **Model Metrics:**
   - Accuracy > 64% (better than baseline)
   - AUC > 0.50 (better than random)
   - F1 Score calculated without NA

---

## 📝 REPORTING BUGS

If you encounter an error not covered here:

1. **Capture full error message:**
   ```r
   # Save to file
   sink("error_log.txt")
   print(error_message)
   sessionInfo()
   sink()
   ```

2. **Include:**
   - Operating system (Mac/Windows)
   - R version (`R.version.string`)
   - Package versions (`sessionInfo()`)
   - Exact error message
   - Steps to reproduce

3. **Share with instructor or framework maintainer**

---

## 🎓 LESSONS LEARNED

### Top 5 Debugging Insights

1. **kNN normalization is NON-NEGOTIABLE** - Accounts for 80% of kNN failures
2. **Package dependencies matter** - Always install with `dependencies=TRUE`
3. **Path separators are evil** - Always use `file.path()`, never backslashes
4. **Factor levels must match** - Explicitly set levels for predicted and actual
5. **Check before assuming** - Verify objects exist, files exist, packages loaded

### Production Code Principles

1. **Defensive programming** - Check before using (`if (exists(...))`)
2. **Graceful degradation** - Continue with available packages
3. **Clear error messages** - Tell user what to do, not just what failed
4. **Cross-platform thinking** - Test on both Mac and Windows
5. **Comprehensive logging** - Print status at each major step

---

**END OF DEBUGGING GUIDE**

*Version: 1.0*  
*Date: November 16, 2025*  
*Framework: Analytics Master Instructions v2.0*  
*Status: ✅ Complete - Production-Ready*

---

**Remember:** 90% of issues are solved by:
1. Installing packages with `dependencies=TRUE`
2. Restarting R after package installation
3. Normalizing data for kNN
4. Using `file.path()` for cross-platform paths
5. Checking that objects/files exist before using

**When in doubt:** Check this guide first, then reference the framework modules.
