# CASE 3: QUICK REFERENCE CARD
## Guardian Insurance - One-Page Cheat Sheet

---

## ⚡ 30-SECOND SETUP

```r
# 1. Install packages (one time only, takes 5-10 min)
install.packages(c("readxl", "dplyr", "caret", "FNN", "rpart", 
                   "rpart.plot", "pROC", "ggplot2"), dependencies = TRUE)

# 2. Restart R: Session > Restart R

# 3. Put files on Desktop:
#    Desktop/Project3/Case3_Guardian_Insurance_PRODUCTION.R
#    Desktop/Project3/_Case3.xlsx

# 4. Run script in RStudio: Click "Source" button
```

---

## 📁 WHAT YOU'LL GET

```
Project3/
├── data/              _Case3.xlsx copied here
├── models/            3 model objects (.rds files)
├── plots/             4 visualizations (.png files)  
├── results/           3 CSV files with metrics/predictions
└── scripts/           Your R code
```

---

## 📊 KEY OUTPUT FILES

| File | What It Shows | Use For |
|------|---------------|---------|
| **Case3_Model_Comparison.csv** | All metrics side-by-side | Finding best model |
| **Case3_CART_Tree.png** | Decision tree visualization | Understanding rules |
| **Case3_ROC_Comparison.png** | Model discrimination | Comparing performance |
| **Case3_All_Predictions.csv** | Every prediction | Detailed analysis |

---

## 🎯 MANAGERIAL QUESTIONS - WHERE TO FIND ANSWERS

**Q1: Which characteristics increase claims?**
- Console: "Odds Ratios" section
- File: CART_Tree.png (top splits)
- Answer: Features with OddsRatio >1.5

**Q2: How well do models classify?**
- File: Case3_Model_Comparison.csv
- Column: Accuracy (% correct overall)
- Column: Sensitivity (% of claims caught)

**Q3: What do visualizations reveal?**
- File: Case3_CART_Tree.png
- Look for: Green (low risk) vs Red (high risk) boxes
- Note: Percentages at each decision point

**Q4: How to adjust policies?**
- Use: Best model from comparison
- Recommendation: Tiered pricing (low/medium/high risk)
- Implementation: Automated scoring at quote stage

**Q5: Which model is most interpretable?**
- CART (Decision Tree) = MOST interpretable
- Logistic Regression = Highly interpretable
- kNN = Moderate interpretability

**Q6: How to integrate into systems?**
- Use: Saved model objects (.rds files)
- Deploy: REST API for real-time scoring
- Timeline: 4-6 months (validation → integration → rollout)

---

## 🔧 TROUBLESHOOTING QUICK FIXES

**"Cannot find _Case3.xlsx"**
```r
# Check location:
list.files("Desktop/Project3/")

# OR copy file:
file.copy("_Case3.xlsx", "Desktop/Project3/data/")
```

**"Could not find function..."**
```r
# Check if package loaded:
"caret" %in% (.packages())

# If FALSE, load it:
library(caret)
```

**"kNN accuracy is terrible"**
- Cause: Data not normalized (CRITICAL!)
- Fix: Script handles automatically
- Check: Console shows "✓ Normalization complete"

**"R crashed during install"**
- Close RStudio completely
- Reopen
- Install packages one at a time
- Restart R after each

---

## 📚 METRICS EXPLAINED (1-MINUTE VERSION)

| Metric | Formula | Good Value | Meaning |
|--------|---------|------------|---------|
| **Accuracy** | (TP+TN) / Total | >70% | % correct overall |
| **Sensitivity** | TP / (TP+FN) | >70% | % of claims we catch |
| **Specificity** | TN / (TN+FP) | >60% | % of non-claims we catch |
| **Precision** | TP / (TP+FP) | >50% | When we say "claim", how often right? |
| **F1 Score** | 2×P×R / (P+R) | >0.60 | Balance of precision & recall |
| **AUC** | Area under ROC | >0.75 | Overall discrimination |

- TP = True Positive (correctly predicted claim)
- TN = True Negative (correctly predicted no claim)
- FP = False Positive (predicted claim but wasn't)
- FN = False Negative (predicted no claim but was)

---

## ⚠️ CRITICAL REMINDERS

**kNN NORMALIZATION IS MANDATORY!**
```r
# ALWAYS do this for kNN:
norm_values <- preProcess(train_data, method = c("center", "scale"))
train_norm <- predict(norm_values, train_data)
valid_norm <- predict(norm_values, valid_data)  # Use SAME norm_values!
```

**Random Seed for Reproducibility:**
```r
set.seed(12345)  # Same results every time
```

**Factor Levels Must Match:**
```r
predicted <- factor(pred, levels = c("NoClaim", "Claimed"))
actual <- factor(act, levels = c("NoClaim", "Claimed"))
```

---

## 📝 CITATIONS (COPY-PASTE READY)

**Methods:**
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer. https://www.statlearning.com/

**R Packages:**
- caret: https://CRAN.R-project.org/package=caret
- FNN: https://CRAN.R-project.org/package=FNN
- rpart: https://CRAN.R-project.org/package=rpart
- pROC: https://CRAN.R-project.org/package=pROC

**Framework:**
- Analytics Master Instructions v2.0
- MODULE_kNN_Classification_Framework.R
- MODULE_Classification_Evaluation_Complete.R

---

## ✅ SUCCESS INDICATORS

**You know it worked when you see:**

1. ✅ Console shows:
   ```
   ╔═══════════════════════════════════════╗
   ║  ANALYSIS COMPLETE - SUCCESS! ✓       ║
   ╚═══════════════════════════════════════╝
   ```

2. ✅ Files created:
   - 3 CSV files in `results/`
   - 4 PNG files in `plots/`
   - 3 RDS files in `models/`

3. ✅ Metrics make sense:
   - Accuracy > 64% (better than baseline)
   - AUC > 0.50 (better than random)
   - No NA values in comparison table

---

## 🚨 MOST COMMON MISTAKES

1. **NOT installing with `dependencies = TRUE`**
   - Missing e1071, recipes, etc.
   - Solution: Reinstall properly

2. **Forgetting to restart R after package install**
   - Functions not available
   - Solution: Session > Restart R

3. **Running sections out of order**
   - Objects not found
   - Solution: Run entire script (Source button)

4. **Files in wrong location**
   - "Cannot open file"
   - Solution: Put files in Desktop/Project3/

5. **Not reading error messages**
   - They tell you exactly what's wrong!
   - Solution: Read the error, Google it

---

## 🎓 ASSIGNMENT COMPLETION CHECKLIST

- [ ] Script ran without errors
- [ ] All output files present
- [ ] Identified best model (check comparison.csv)
- [ ] Answered Q1: Feature importance (odds ratios)
- [ ] Answered Q2: Model performance (metrics)
- [ ] Answered Q3: Visualization insights (tree)
- [ ] Answered Q4: Business recommendations
- [ ] Answered Q5: Interpretability ranking
- [ ] Answered Q6: Implementation plan
- [ ] Included citations (ISLR + R packages)
- [ ] Proofread report

---

## 📞 HELP PRIORITY

1. **First:** Read Debugging Guide (Section # for your error)
2. **Second:** Check SOP Beginners Guide (step-by-step)
3. **Third:** Google error message + "R"
4. **Fourth:** Ask instructor/TA

---

## 🎉 YOU'RE DONE!

If you can check all these boxes:
- ✅ Script completed successfully
- ✅ Have all output files
- ✅ Can open and read Case3_Model_Comparison.csv
- ✅ Understand what accuracy/AUC mean
- ✅ Can explain which model is best and why

**Congratulations!** You just completed a professional ML project! 🚀

---

**Print this page and keep it handy while working on Case 3!**

*Framework: Analytics Master Instructions v2.0 | Quality: Production Grade | Date: Nov 16, 2025*
