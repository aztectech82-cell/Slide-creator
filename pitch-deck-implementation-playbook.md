# Pitch Deck Implementation Playbook
*How to Build Executive-Level Presentations with Claude*

## 🚀 QUICK START GUIDE

### **OPTION 1: Use Claude.ai (This Chat)**

**Best For:**
- One-off presentations
- Quick iterations with visual feedback
- When you need downloadable files immediately
- Learning and experimenting

**How To Use:**
```
"Create a Series A investor pitch deck for [company name], 
a [description]. Include:
- Problem: [specific problem]
- Solution: [your solution]
- Market: [TAM/SAM/SOM]
- Traction: [key metrics]
- Team: [founders]
- Ask: $[amount] for [use]

Use bold, modern design with [color palette].
Target audience: [specific VCs/investors]."
```

---

### **OPTION 2: Use Claude Code (Desktop/Terminal)**

**Best For:**
- Batch processing multiple decks
- Saving directly to desktop folders
- Building reusable brand templates
- Complex automation workflows

**Setup Commands:**
```bash
# Create your pitch deck workspace
mkdir -p ~/Desktop/PitchDecks
cd ~/Desktop/PitchDecks

# Initialize your project structure
mkdir -p templates/investor
mkdir -p templates/sales
mkdir -p templates/board
mkdir -p output
mkdir -p brand-assets
```

---

## 📦 COMPLETE WORKFLOW: CLAUDE.AI

### **Step 1: Gather Your Content**
Create a content document first (use this template):

```markdown
# Pitch Deck Content Brief

## Company Info
- Name: [Company Name]
- Tagline: [One-liner]
- Website: [URL]

## Deck Type
[ ] Investor Pitch (Series A)
[ ] Sales Pitch (Enterprise)
[ ] Board Update

## Core Content

### Problem
[2-3 sentences describing the pain point]

### Solution
[How you solve it uniquely]

### Market Opportunity
- TAM: $[amount]
- SAM: $[amount]
- SOM: $[amount]
- Growth rate: [X%] CAGR

### Traction
- Revenue: $[X] ARR/MRR
- Users: [X] (growing [X%] MoM)
- Key customers: [names]

### Team
- [Name], CEO - [background]
- [Name], CTO - [background]
- [Name], COO - [background]

### Financials
- Current burn: $[X]/month
- Runway: [X] months
- Revenue projections: [attach model]

### The Ask
- Raising: $[X]M
- Use of funds: [breakdown]
- Milestones: [3-5 SMART goals]

## Design Preferences
- Color palette: [primary, secondary, accent]
- Font style: [modern/classic/bold]
- Reference decks: [links to inspiration]
```

### **Step 2: Request the Deck**
Use this exact prompt structure:

```
I need an executive-level [DECK TYPE] presentation. 

USE THE FRAMEWORK: Read /home/claude/executive-pitch-deck-framework.md

CONTENT: [Paste your content brief above]

REQUIREMENTS:
- [X] slides total
- Bold, professional design
- Color palette: [colors]
- Include data visualizations for [specific metrics]
- Target audience: [specific]
- Tone: [confident/partnership-focused/analytical]

Create the full presentation with visual validation.
```

### **Step 3: Iterate Based on Feedback**
```
"Slide 3 needs more impact - make the problem statement stronger with a stat"
"Slide 7 - change the bar chart to a line graph showing growth trajectory"
"Color scheme is too conservative - make it bolder with gradients"
```

---

## 💻 COMPLETE WORKFLOW: CLAUDE CODE

### **What You'll Build**
A complete pitch deck generation system that:
- Saves to your Desktop automatically
- Uses your brand assets
- Creates multiple deck types from templates
- Includes version control

### **System Architecture**
```
~/Desktop/PitchDecks/
├── brand-assets/
│   ├── logo.png
│   ├── colors.css
│   └── fonts/
├── templates/
│   ├── investor/
│   ├── sales/
│   └── board/
├── content/
│   └── [company-name]/
│       ├── company-info.json
│       ├── metrics.json
│       └── team.json
├── output/
│   └── [date]-[deck-type]-[version].pptx
└── scripts/
    ├── generate-deck.js
    ├── update-metrics.js
    └── batch-create.js
```

### **Core Script Template**
Save this as `generate-deck.js`:

```javascript
#!/usr/bin/env node

const pptxgen = require("pptxgenjs");
const { html2pptx } = require("@ant/html2pptx");
const fs = require("fs");
const path = require("path");

// Configuration
const CONFIG = {
  outputDir: path.join(process.env.HOME, 'Desktop', 'PitchDecks', 'output'),
  brandAssets: path.join(process.env.HOME, 'Desktop', 'PitchDecks', 'brand-assets'),
  templateDir: path.join(process.env.HOME, 'Desktop', 'PitchDecks', 'templates')
};

// Load company data
function loadCompanyData(companyName) {
  const dataPath = path.join(CONFIG.outputDir, '..', 'content', companyName);
  return {
    company: JSON.parse(fs.readFileSync(`${dataPath}/company-info.json`, 'utf8')),
    metrics: JSON.parse(fs.readFileSync(`${dataPath}/metrics.json`, 'utf8')),
    team: JSON.parse(fs.readFileSync(`${dataPath}/team.json`, 'utf8'))
  };
}

// Generate deck
async function generateInvestorDeck(companyName, deckType = 'investor') {
  const data = loadCompanyData(companyName);
  const pptx = new pptxgen();
  pptx.layout = "LAYOUT_16x9";
  
  // Add slides using html2pptx
  // (You'll expand this with actual slide generation)
  
  // Save with timestamp
  const timestamp = new Date().toISOString().split('T')[0];
  const filename = `${timestamp}-${companyName}-${deckType}.pptx`;
  await pptx.writeFile(path.join(CONFIG.outputDir, filename));
  
  console.log(`✓ Generated: ${filename}`);
  return filename;
}

// CLI interface
if (require.main === module) {
  const [companyName, deckType] = process.argv.slice(2);
  if (!companyName) {
    console.error('Usage: node generate-deck.js <company-name> [deck-type]');
    process.exit(1);
  }
  generateInvestorDeck(companyName, deckType || 'investor');
}

module.exports = { generateInvestorDeck };
```

### **Data Structure Templates**

**company-info.json:**
```json
{
  "name": "YourCompany Inc.",
  "tagline": "We help X solve Y through Z",
  "website": "https://yourcompany.com",
  "founded": "2024",
  "stage": "Series A",
  "logo": "logo.png",
  "colors": {
    "primary": "#2C3E50",
    "secondary": "#3498DB",
    "accent": "#E74C3C"
  }
}
```

**metrics.json:**
```json
{
  "revenue": {
    "arr": 2500000,
    "mrr": 208333,
    "growth_rate_mom": 0.15
  },
  "users": {
    "total": 50000,
    "active": 35000,
    "growth_rate_mom": 0.12
  },
  "market": {
    "tam": 50000000000,
    "sam": 5000000000,
    "som": 500000000
  },
  "unit_economics": {
    "cac": 250,
    "ltv": 1200,
    "ltv_cac_ratio": 4.8
  }
}
```

**team.json:**
```json
{
  "founders": [
    {
      "name": "Jane Doe",
      "role": "CEO & Co-founder",
      "background": "Ex-Google PM, Stanford MBA",
      "linkedin": "https://linkedin.com/in/janedoe"
    }
  ],
  "advisors": [
    {
      "name": "John Smith",
      "role": "Advisor - GTM",
      "background": "Former VP Sales at Salesforce"
    }
  ]
}
```

### **Using the System in Claude Code**

**Prompt for Claude Code:**
```
Set up my pitch deck generation system in ~/Desktop/PitchDecks

1. Create the directory structure
2. Install required dependencies (pptxgenjs, html2pptx)
3. Create the generate-deck.js script
4. Set up data templates for my company: [YOUR COMPANY NAME]
5. Generate my first investor pitch deck

Then show me how to:
- Update metrics easily
- Generate new versions
- Create different deck types (investor, sales, board)
```

---

## 🎨 DESIGN SYSTEM TEMPLATES

### **CSS Variables for Consistent Branding**
Save as `brand-assets/colors.css`:

```css
:root {
  /* Primary Colors */
  --color-primary: #2C3E50;
  --color-secondary: #3498DB;
  --color-accent: #E74C3C;
  
  /* Gradients */
  --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --gradient-success: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  
  /* Typography */
  --font-heading: 'Montserrat', sans-serif;
  --font-body: 'Open Sans', sans-serif;
  --font-size-title: 44px;
  --font-size-heading: 32px;
  --font-size-body: 18px;
  
  /* Spacing */
  --spacing-xl: 60px;
  --spacing-lg: 40px;
  --spacing-md: 24px;
  --spacing-sm: 16px;
}
```

---

## 📊 ADVANCED FEATURES

### **Dynamic Data Visualization**
For financial projections, traction metrics:

```javascript
// Example: Adding growth chart
const growthData = [
  { name: 'Q1', revenue: 100 },
  { name: 'Q2', revenue: 150 },
  { name: 'Q3', revenue: 225 },
  { name: 'Q4', revenue: 340 },
];

slide.addChart(pptx.charts.LINE, growthData, {
  x: 1.0,
  y: 2.0,
  w: 8.0,
  h: 4.0,
  chartColors: ['3498DB'],
  showTitle: false,
  showLegend: false
});
```

### **Batch Processing**
Create multiple versions:

```bash
# In Claude Code
node scripts/batch-create.js investor sales board
```

### **Version Control**
```bash
# Initialize git for your pitch decks
cd ~/Desktop/PitchDecks
git init
git add .
git commit -m "Initial pitch deck system"

# Track iterations
git commit -m "Updated Q4 metrics for investor deck"
```

---

## 🔄 MAINTENANCE WORKFLOW

### **Monthly Updates**
1. Update metrics.json with latest data
2. Regenerate all active decks
3. Archive old versions
4. Review design trends and refresh if needed

### **A/B Testing**
Create variations to test what resonates:
```
- Version A: Problem-first approach
- Version B: Solution-first approach
- Version C: Traction-first approach
```

---

## 🎯 INTEGRATION WITH OTHER TOOLS

### **Export to Google Slides**
```bash
# Upload to Google Drive API
# (Claude Code can automate this)
```

### **Generate Presenter Notes**
```javascript
// Add speaker notes to slides
slide.addNotes('Remember to emphasize the 15% MoM growth here');
```

### **Create Accompanying Materials**
```
- One-pager (PDF)
- Executive summary (Word doc)
- Financial model (Excel)
- Demo video script
```

---

## 📈 MEASURING SUCCESS

Track these metrics for your pitch decks:
- **Response Rate**: How many recipients reply?
- **Meeting Conversion**: Deck → meeting rate
- **Funding Success**: Meeting → term sheet rate
- **Average Time to Close**: First pitch → close

### **Feedback Loop**
After each pitch:
1. Ask "What resonated most?"
2. Ask "What concerns do you have?"
3. Update deck based on patterns
4. Version control your learnings

---

## 🚨 TROUBLESHOOTING

### **Common Issues in Claude.ai**
- **Slides look cramped**: Request more spacing/padding
- **Colors clash**: Provide specific hex codes
- **Charts unclear**: Specify exactly what to emphasize
- **Text overflow**: Request font size reduction

### **Common Issues in Claude Code**
- **npm install fails**: Check network permissions
- **Files not saving to Desktop**: Verify path permissions
- **Design inconsistencies**: Use CSS variables
- **Slow generation**: Optimize image sizes

---

## 🎓 LEARNING PATH

### **Beginner**
Week 1: Create your first deck in Claude.ai
Week 2: Refine design based on feedback
Week 3: Practice delivery with friends

### **Intermediate**
Week 4: Set up Claude Code system
Week 5: Create your first automated workflow
Week 6: Build reusable templates

### **Advanced**
Week 7: A/B test different approaches
Week 8: Integrate with your CRM
Week 9: Build full pitch stack (deck + one-pager + model)

---

## 📚 ADDITIONAL RESOURCES

### **Templates Available**
- YC Standard Pitch Deck Template
- Sequoia Capital Format
- 500 Startups Template
- Enterprise Sales Deck Template
- Board Meeting Deck Template

### **Style Guides**
- Silicon Valley Tech Startup Style
- Financial Services Professional
- Healthcare/Biotech Conservative
- Consumer/DTC Bold & Colorful
- B2B SaaS Clean & Modern

---

## 🎬 READY TO BUILD?

### **For Claude.ai Users:**
```
Start by saying:

"Using the framework you created, build me a [DECK TYPE] 
for [COMPANY NAME]. Here's my content: [paste content brief]"
```

### **For Claude Code Users:**
```
Start by saying:

"Set up my pitch deck generation system following the 
implementation playbook. My company is [NAME] and we 
[DESCRIPTION]."
```

---

*Remember: The best pitch deck is one that gets you to the next conversation. 
Iterate based on real feedback, not assumptions.*
