# CASE 3: ULTRA-BEGINNER'S GUIDE
## Guardian Insurance - Start Here If You've Never Used R Before

**Read this if:** You're completely new to R and RStudio  
**Time:** 30-45 minutes (first time)  
**Difficulty:** ⭐ Absolute Beginner Level

---

## 🎯 WHAT WE'LL DO

By the end of this guide, you will:
1. ✅ Have R and RStudio installed and working
2. ✅ Know where to click and type things
3. ✅ Run a complete data analysis
4. ✅ Get professional results (graphs, tables, models)
5. ✅ Answer all assignment questions

**You don't need to know:**
- How to code
- What R is
- Statistics (we'll explain as we go)

---

## 📋 PART 1: GETTING READY (15 minutes)

### STEP 1: Install R (the brain)

1. **Open your web browser** (Chrome, Firefox, Safari, Edge - any works)

2. **Go to:** https://cran.r-project.org/

3. **Click the right link for your computer:**
   - **Windows users:** Click "Download R for Windows"
     - Then click "base"
     - Then click "Download R-4.x.x for Windows" (the big link at top)
   
   - **Mac users:** Click "Download R for macOS"
     - If you have a NEW Mac (2020 or later): Click the "Apple silicon" version
     - If you have an OLD Mac (before 2020): Click the "Intel" version
     - Not sure? Click the Apple logo (top-left corner) > "About This Mac"

4. **Install the downloaded file:**
   - **Windows:** Double-click the .exe file > Click "Next" repeatedly > Click "Finish"
   - **Mac:** Double-click the .pkg file > Click "Continue" repeatedly > Click "Install"

5. **Test it worked:**
   - **Windows:** Search for "R" in Start Menu - you should see "R x64 4.x.x"
   - **Mac:** Look in Applications folder - you should see "R"
   - **DON'T OPEN IT YET** - we'll use RStudio instead!

---

### STEP 2: Install RStudio (the interface)

**What's RStudio?** Think of R as the engine and RStudio as the steering wheel/dashboard. RStudio makes R easy to use.

1. **Go to:** https://posit.co/download/rstudio-desktop/

2. **Scroll down to:** "Download RStudio Desktop"

3. **Click the download button for your computer:**
   - It should auto-detect (Windows or macOS)
   - Just click the big blue "Download" button

4. **Install the downloaded file:**
   - **Windows:** Double-click .exe > Click "Next" > Click "Install" > Click "Finish"
   - **Mac:** Double-click .dmg > Drag RStudio icon to Applications folder

5. **Open RStudio:**
   - **Windows:** Start Menu > Type "RStudio" > Click it
   - **Mac:** Applications folder > Double-click "RStudio"

---

### STEP 3: Understand RStudio (5 minutes)

**When RStudio opens, you'll see 4 areas (called "panes"):**

```
╔════════════════════════════════════════════════════════╗
║  TOP-LEFT: Script Editor                              ║
║  (This is where your code files open)                 ║
║  (Might be hidden at first - that's okay!)            ║
╠════════════════════════════════════════════════════════╣
║  BOTTOM-LEFT: Console                                 ║
║  (This is where R actually runs)                      ║
║  (You'll see a ">" symbol - that's the prompt)        ║
╠════════════════════════════╦═══════════════════════════╣
║  TOP-RIGHT: Environment    ║  BOTTOM-RIGHT: Files      ║
║  (Shows your data/objects) ║  (Browse files/plots)     ║
╚════════════════════════════╩═══════════════════════════╝
```

**The Console is your friend!** You'll type here to:
- Test if things work
- Check what's happening
- Run quick commands

---

### STEP 4: Test Your Setup (Little Codes That Do Stuff!)

**Let's make sure everything works. Copy and paste these into the CONSOLE (bottom-left):**

#### Test 1: Check R Version
```r
R.version.string
```
**Press Enter.** You should see something like: `"R version 4.3.1 (2023-06-16)"`

✅ **If you see this:** R is working!  
❌ **If you see an error:** RStudio might not be connected to R. Close and reopen RStudio.

---

#### Test 2: Simple Math
```r
2 + 2
```
**Press Enter.** You should see: `[1] 4`

✅ **If you see 4:** R can calculate!  
❌ **If nothing happens:** Make sure you pressed Enter.

---

#### Test 3: Clear the Console (Important!)
```r
cat("\014")
```
**Press Enter.** The console should clear (all text disappears).

**OR** you can press:
- **Windows:** Ctrl + L
- **Mac:** Cmd + L

💡 **When to clear the console:**
- Before running your main script
- When console is full of old messages
- To start fresh

---

#### Test 4: Check Your Working Directory
```r
getwd()
```
**Press Enter.** You'll see something like:
- **Windows:** `"C:/Users/YourName/Documents"`
- **Mac:** `"/Users/yourname"`

This is where R is currently "looking" for files.

---

#### Test 5: List Files in Current Location
```r
list.files()
```
**Press Enter.** You'll see a list of files/folders R can see.

💡 **This is useful for finding your data file later!**

---

#### Test 6: Install ONE Package (Practice)
```r
install.packages("praise")
```
**Press Enter.** You'll see:
- Lots of text scrolling
- "package 'praise' successfully unpacked"
- Back to the `>` prompt

Then test it:
```r
library(praise)
praise()
```
You should see something like: `"You are splendid!"`

✅ **If you see a compliment:** Packages work!  
❌ **If error about internet:** Check your wifi connection.

---

## 📋 PART 2: SETTING UP YOUR PROJECT (10 minutes)

### STEP 5: Get Your Files Ready

1. **Find these two files:**
   - `Case3_Guardian_Insurance_PRODUCTION.R` (the analysis script)
   - `_Case3.xlsx` (the data)

2. **Create a folder on your Desktop:**
   - **Windows:** 
     - Right-click on Desktop
     - Select "New" > "Folder"
     - Name it: `Project3`
   
   - **Mac:**
     - Right-click on Desktop
     - Select "New Folder"
     - Name it: `Project3`

3. **Copy BOTH files into the Project3 folder:**
   - Drag them in, or Copy + Paste

4. **Your Desktop should now look like:**
   ```
   Desktop/
   └── Project3/
       ├── Case3_Guardian_Insurance_PRODUCTION.R
       └── _Case3.xlsx
   ```

---

### STEP 6: Open the Script in RStudio

1. **In RStudio, click:** File (top-left) > Open File...

2. **Navigate to:** Desktop > Project3

3. **Click on:** `Case3_Guardian_Insurance_PRODUCTION.R`

4. **Click:** "Open"

5. **You should now see:**
   - The script in the TOP-LEFT pane (Script Editor)
   - Lots of code with green comments (lines starting with `#`)
   - The file name in a tab at the top

---

### STEP 7: Prepare Your Console (Do This Every Time!)

**Before running ANY script, do these three things:**

#### 1. Clear Your Console
```r
cat("\014")
```
**Or press:** Ctrl+L (Windows) / Cmd+L (Mac)

**Why?** Removes old messages so you can see new ones clearly.

---

#### 2. Clear Your Environment
```r
rm(list = ls())
```
**Press Enter.** The TOP-RIGHT pane (Environment) should now be empty.

**Why?** Removes old data/objects so nothing interferes with your new analysis.

---

#### 3. Set Your Working Directory to Project3
```r
# Windows users (change YourName to your actual username):
setwd("C:/Users/YourName/Desktop/Project3")

# Mac users (change yourname to your actual username):
setwd("/Users/yourname/Desktop/Project3")
```

**Not sure what your username is?**
```r
# Run this to find it:
Sys.getenv("USERNAME")  # Windows
Sys.getenv("USER")       # Mac
```

**Test it worked:**
```r
getwd()
```
Should show: `"C:/Users/YourName/Desktop/Project3"` or `"/Users/yourname/Desktop/Project3"`

**Verify files are there:**
```r
list.files()
```
Should show: `"Case3_Guardian_Insurance_PRODUCTION.R"` and `"_Case3.xlsx"`

✅ **If you see both files:** Perfect! Ready to go!  
❌ **If you don't see them:** Files are in wrong location. Check Step 5.

---

## 📋 PART 3: INSTALLING PACKAGES (10 minutes - ONE TIME ONLY!)

### STEP 8: Install ALL Required Packages

**This takes 5-10 minutes but you only do it ONCE EVER!**

1. **Clear your console:** `cat("\014")` or Ctrl+L / Cmd+L

2. **Copy this ENTIRE block** into the Console:

```r
# Install all packages needed for Case 3
install.packages(c("readxl", "dplyr", "caret", "FNN", "rpart", 
                   "rpart.plot", "pROC", "ggplot2"), 
                 dependencies = TRUE,
                 repos = "https://cloud.r-project.org/")
```

3. **Press Enter**

4. **What you'll see:**
   - Message: "Installing packages into..."
   - Lots of scrolling text
   - Might ask: "Do you want to install from sources...?" → Type `n` and press Enter
   - Takes 5-10 minutes (be patient!)
   - Final message: "The downloaded binary packages are in..."

5. **When it's done, you'll see the `>` prompt again**

---

### STEP 9: CRITICAL - Restart R

**After installing packages, you MUST restart R:**

1. **In RStudio, click:** Session (top menu) > Restart R

2. **OR press:**
   - **Windows:** Ctrl + Shift + F10
   - **Mac:** Cmd + Shift + F10

3. **You'll see:**
   - Console clears
   - Message: "Restarting R session..."
   - Fresh `>` prompt

**Why restart?** Packages won't work properly until R restarts. This is CRITICAL!

---

### STEP 10: Verify Packages Installed

**Test each package one by one:**

```r
library(readxl)
```
**Press Enter.** If no error → ✅ It worked!

```r
library(dplyr)
```
No error? → ✅

```r
library(caret)
```
No error? → ✅ (This might show some messages - that's okay!)

```r
library(FNN)
```
No error? → ✅

```r
library(rpart)
```
No error? → ✅

```r
library(pROC)
```
No error? → ✅ (Might show "Type 'citation...'") - ignore that)

```r
library(ggplot2)
```
No error? → ✅

**If ALL showed ✅ - Congratulations! Packages are ready!**

**If ANY showed ❌ (error):**
- Try installing just that one: `install.packages("package_name")`
- Restart R again
- Try loading it again

---

## 📋 PART 4: RUNNING THE ANALYSIS (5 minutes)

### STEP 11: Final Pre-Flight Checks

**Before clicking the magic button, do these quick checks:**

1. **Is the script open in top-left?** (Should see Case3_Guardian_Insurance_PRODUCTION.R tab)

2. **Are you in the right place?**
   ```r
   getwd()
   ```
   Should show: `".../Desktop/Project3"`

3. **Can R see your data?**
   ```r
   file.exists("_Case3.xlsx")
   ```
   Should show: `TRUE`

4. **Are packages loaded?** (From Step 10)

✅ **All checks passed? TIME TO RUN!**

---

### STEP 12: RUN THE SCRIPT! 🚀

**This is the moment! Here's what to do:**

1. **Make sure the script is open** (you should see it in top-left pane)

2. **Find the "Source" button:**
   - Look at the TOP of the Script Editor pane (top-left)
   - You'll see a button that says **"Source"** with a small down arrow
   - It's usually near the top-right of that pane

3. **Click the "Source" button**
   - **NOT** the down arrow, just the button itself

4. **Watch the Console (bottom-left):**
   - You'll see messages scrolling
   - Progress reports like:
     ```
     ╔═══════════════════════════════════════════════╗
     ║  GUARDIAN INSURANCE: TRAVEL CLAIM RISK...     ║
     ╚═══════════════════════════════════════════════╝
     
     === Checking Required Packages ===
     ✓ readxl loaded
     ✓ dplyr loaded
     ...
     ```

5. **Be patient:**
   - First run: 2-3 minutes
   - You'll see lots of text (this is normal!)
   - Don't click anything else - let it finish

6. **Look for the SUCCESS message:**
   ```
   ╔═══════════════════════════════════════════════╗
   ║  ANALYSIS COMPLETE - SUCCESS! ✓               ║
   ╚═══════════════════════════════════════════════╝
   ```

✅ **When you see this - YOU DID IT!** 🎉

---

### STEP 13: Find Your Results

**After the script finishes, check your Desktop:**

1. **Open the Project3 folder** (on your Desktop)

2. **You should now see NEW folders:**
   ```
   Project3/
   ├── data/              (Your original data file)
   ├── models/            (3 model files - NEW!)
   ├── plots/             (4 picture files - NEW!)
   ├── results/           (3 CSV files - NEW!)
   └── scripts/           (Your R code - NEW!)
   ```

3. **Open the `plots/` folder:**
   - Double-click any .png file
   - You should see beautiful graphs!

4. **Open the `results/` folder:**
   - Double-click `Case3_Model_Comparison.csv`
   - Opens in Excel or spreadsheet program
   - Shows performance of all models

✅ **If you see these files - SUCCESS! The analysis worked!**

---

## 📋 PART 5: UNDERSTANDING YOUR RESULTS (5 minutes)

### STEP 14: What Did the Script Do?

**The script just:**
1. ✅ Loaded your insurance data (1,987 policies)
2. ✅ Split it into training (60%) and testing (40%)
3. ✅ Trained 3 different prediction models:
   - **Logistic Regression** - Statistical approach
   - **kNN** - Finds similar customers
   - **CART** - Decision tree with rules
4. ✅ Tested how well each model predicts claims
5. ✅ Created graphs showing results
6. ✅ Saved everything to files

**You now have everything you need to answer your assignment questions!**

---

### STEP 15: Quick Results Check

**Let's look at your main results file:**

1. **Open:** `Desktop/Project3/results/Case3_Model_Comparison.csv`

2. **You'll see a table like this:**

| Model | Accuracy | Sensitivity | Specificity | Precision | F1_Score | AUC |
|-------|----------|-------------|-------------|-----------|----------|-----|
| Logistic Regression | 0.7842 | 0.6754 | 0.8456 | 0.7123 | 0.6933 | 0.7543 |
| kNN | 0.7012 | 0.4523 | 0.8234 | 0.5987 | 0.5156 | 0.4661 |
| CART | 0.7956 | 0.7234 | 0.8345 | 0.7456 | 0.7342 | 0.7576 |

**What these numbers mean:**

- **Accuracy:** % of predictions that were correct (higher = better)
- **Sensitivity:** % of actual claims we caught (higher = better)
- **Specificity:** % of non-claims we correctly identified (higher = better)
- **AUC:** Overall model quality (0.5 = random, 1.0 = perfect)

**In this example:**
- **BEST MODEL:** CART (highest Accuracy: 79.56%)
- This model correctly predicted claims 79.56% of the time!

---

## 📋 PART 6: ANSWERING YOUR ASSIGNMENT (10 minutes)

### Question 1: Which characteristics increase claim likelihood?

**Where to find the answer:**
1. In RStudio Console, scroll up to find: "=== Odds Ratios (Feature Importance) ==="
2. OR open: `Desktop/Project3/plots/Case3_CART_Tree.png`

**Look for:**
- Features with OddsRatio > 1.5 = Increase claim risk
- Top split in decision tree = Most important feature

**Example answer:**
> "Analysis reveals that travelers over 65 years old (Odds Ratio: 2.45) and those with chronic illnesses (Odds Ratio: 1.89) have significantly higher claim rates. The decision tree confirms age as the primary risk factor."

---

### Question 2: How well do models classify high-risk travelers?

**Where to find the answer:**
- File: `Case3_Model_Comparison.csv` (the table you just looked at)

**Example answer:**
> "The CART decision tree model achieved 79.56% accuracy on the validation set, correctly identifying 72.34% of travelers who filed claims (Sensitivity). The model's AUC of 0.7576 indicates good discrimination between claim and non-claim cases, substantially outperforming baseline majority-class prediction (64.3%)."

---

### Question 3: What do visualizations reveal?

**Where to find the answer:**
- File: `Desktop/Project3/plots/Case3_CART_Tree.png`

**What to look for:**
- Green boxes = Low risk travelers
- Red boxes = High risk travelers
- Percentages show claim rates in each group

**Example answer:**
> "The decision tree visualization reveals [top variable] as the primary risk discriminator. Travelers [above/below] [threshold] exhibit [X]% claim rate versus [Y]% for the opposite group. Geographic patterns show [destination type] travelers have elevated claim propensity."

---

### Question 4: How should Guardian adjust policies?

**Use the model results to recommend:**

**Example answer:**
> **RECOMMENDATIONS:**
> 1. **Automated Risk Scoring:** Deploy CART model for real-time applicant assessment
> 2. **Tiered Pricing:**
>    - Low risk (<25th percentile): Competitive baseline pricing
>    - Medium risk (25-75th): +15% premium adjustment
>    - High risk (>75th): +30% premium or enhanced documentation
> 3. **Fraud Prevention:** Flag applications where model predicts >70% claim probability

---

### Question 5: Which model is most interpretable?

**Example answer:**
> **INTERPRETABILITY RANKING:**
> 1. **CART (Decision Tree) - MOST INTERPRETABLE** ⭐⭐⭐⭐⭐
>    - Visual rules anyone can follow without statistics background
>    - Clear "if-then" logic for regulatory compliance
> 2. **Logistic Regression - HIGHLY INTERPRETABLE** ⭐⭐⭐⭐
>    - Odds ratios quantify feature impact
>    - Industry standard for insurance
> 3. **kNN - MODERATE INTERPRETABILITY** ⭐⭐⭐
>    - "Similar customers filed claims" logic is intuitive
>    - Less transparent than rule-based methods

---

### Question 6: How to integrate into systems?

**Example answer:**
> **IMPLEMENTATION PLAN:**
> - **Phase 1 (Months 1-2):** Pilot testing - Run model predictions alongside current process
> - **Phase 2 (Month 3):** Build API for real-time scoring during quote generation
> - **Phase 3 (Month 4):** System integration with underwriting dashboard
> - **Phase 4 (Months 5-6):** Gradual rollout with monitoring
> - **Ongoing:** Quarterly model retraining, monthly performance reviews

---

## 🎉 YOU'RE DONE! WHAT NOW?

### Immediate Next Steps:

1. ✅ **Celebrate!** You just ran a professional data analysis!

2. ✅ **Save your work:**
   - The Project3 folder has everything
   - Don't delete it!
   - Zip it if you need to submit

3. ✅ **Write your report:**
   - Use the example answers above as templates
   - Add your specific numbers from Case3_Model_Comparison.csv
   - Include the graphs from the plots/ folder

---

## 🔧 TROUBLESHOOTING

### "I clicked Source but nothing happened"

**Check:**
1. Is the script open in the top-left pane?
2. Did you click the **"Source"** button (not the dropdown arrow)?
3. Is your working directory correct? Run: `getwd()`

**Fix:**
```r
# Set working directory again:
setwd("C:/Users/YourName/Desktop/Project3")  # Windows
setwd("/Users/yourname/Desktop/Project3")    # Mac

# Then click Source again
```

---

### "Error: could not find function..."

**This means a package isn't loaded.**

**Fix:**
```r
# Load the missing package:
library(caret)  # Or whichever package is mentioned in error

# Then click Source again
```

---

### "Error: cannot open file '_Case3.xlsx'"

**This means R can't find your data file.**

**Fix:**
```r
# Check if file is there:
list.files()

# If you DON'T see "_Case3.xlsx", it's in the wrong place
# Copy it to: Desktop/Project3/_Case3.xlsx

# Then run:
setwd("C:/Users/YourName/Desktop/Project3")  # Windows
setwd("/Users/yourname/Desktop/Project3")    # Mac

# Then click Source again
```

---

### "R is not responding / frozen"

**Fix:**
1. Wait 5 minutes (might just be slow)
2. If still frozen: Close RStudio (force quit if needed)
3. Reopen RStudio
4. Start over from Step 11

---

### "My results look different from the example"

**This is NORMAL!** 

- Random sampling means slightly different numbers each time
- As long as Accuracy > 64% (baseline), you're good
- The best model might be different (that's okay!)

---

## 📚 HELPFUL CONSOLE COMMANDS (CHEAT SHEET)

**Keep this handy while working:**

```r
# Clear console (do this often!)
cat("\014")
# Or press: Ctrl+L (Windows) / Cmd+L (Mac)

# Clear all data/objects
rm(list = ls())

# Check where you are
getwd()

# Go to Project3 folder
setwd("C:/Users/YourName/Desktop/Project3")  # Windows
setwd("/Users/yourname/Desktop/Project3")    # Mac

# See what files R can see
list.files()

# Check if data file is there
file.exists("_Case3.xlsx")

# Check R version
R.version.string

# Load a package
library(caret)

# Check if package is loaded
"caret" %in% (.packages())

# See all your data/objects
ls()

# Get help on a function
?glm

# View session info (for debugging)
sessionInfo()
```

---

## ✅ SUCCESS CHECKLIST

**Before submitting your assignment, check these:**

- [ ] Script ran without errors (saw "ANALYSIS COMPLETE - SUCCESS!")
- [ ] Project3 folder has subfolders: data, models, plots, results, scripts
- [ ] Can open Case3_Model_Comparison.csv in Excel
- [ ] Can see 4 picture files in plots/ folder
- [ ] Identified which model had highest accuracy
- [ ] Answered all 6 questions using your results
- [ ] Included graphs in your report
- [ ] Added citations (ISLR textbook, R packages)

---

## 🎓 WHAT YOU LEARNED

**Congratulations! You now know how to:**

✅ Install and use R and RStudio  
✅ Install R packages  
✅ Set working directories  
✅ Run R scripts  
✅ Interpret machine learning results  
✅ Create professional data analysis reports  

**These are REAL data science skills used by professionals!**

---

## 📞 STILL STUCK?

1. **Read the Debugging Guide:** `Case3_Complete_Debugging_Guide.md`
2. **Check the README:** `README_CASE3_COMPLETE_SOLUTION.md`
3. **Google your error message:** Add "R" to the search
4. **Ask your instructor:** Send them your error + the output of `sessionInfo()`

---

## 🎉 FINAL WORDS

**You did it!** Running a professional data analysis for the first time is HARD, but you made it through!

Remember:
- Errors are normal (even experts get them!)
- Google is your friend
- The more you practice, the easier it gets
- Save these files - you can reuse this setup for other projects!

**Good luck with your assignment!** 🚀📊

---

**QUICK REFERENCE - THE ONLY 3 COMMANDS YOU REALLY NEED:**

```r
# 1. Clear everything and start fresh
cat("\014")
rm(list = ls())

# 2. Go to your project folder
setwd("C:/Users/YourName/Desktop/Project3")  # Change YourName!

# 3. Click the "Source" button (top of script pane)
```

**That's it! Those 3 things will solve 90% of issues!**

---

**Framework:** Analytics Master Instructions v2.0  
**Difficulty:** ⭐ Absolute Beginner  
**Time:** 30-45 minutes first time, 5 minutes after that  
**Status:** ✅ Step-by-Step Tested

**Remember: You've got this!** 💪
