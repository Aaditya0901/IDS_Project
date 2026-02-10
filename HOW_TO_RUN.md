# How to Run This Project

This guide explains how to set up and run the Intrusion Detection System project from scratch.

---

##  Prerequisites

- **Python 3.10 or higher** installed
- **10 GB free disk space** (for dataset)
- **Windows, macOS, or Linux**

---

##  Quick Start (5 Steps)

### Step 1: Clone/Download the Project
```bash
# If using Git
git clone <repository-url>
cd IDS_Project

# Or simply download and extract the ZIP file
```

---

### Step 2: Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your terminal.

---

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

This installs:
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- jupyter

**Time:** ~2-3 minutes

---

### Step 4: Download Dataset (if not included)

If the `data/` folder is empty:

1. Visit: https://research.unsw.edu.au/projects/unsw-nb15-dataset
2. Download "UNSW-NB15 - CSV Files"
3. Extract `UNSW_NB15_training-set.csv` and `UNSW_NB15_testing-set.csv`
4. Place both files in the `data/` folder

---

### Step 5: Run the Notebook
```bash
jupyter notebook notebooks/exploration.ipynb
```

OR open in VS Code:
1. Open `notebooks/exploration.ipynb`
2. Select Python kernel (venv)
3. Run All Cells

**Time:** ~2-3 minutes to complete all cells

---

##  Project Structure
```
IDS_Project/
├── data/
│   ├── UNSW_NB15_training-set.csv    # Training data
│   └── UNSW_NB15_testing-set.csv     # Testing data
├── notebooks/
│   └── exploration.ipynb             # Main analysis notebook
├── models/
│   └── ids_random_forest.pkl         # Pre-trained model
├── results/
│   ├── confusion_matrix.png          # Visualization
│   └── performance_metrics.txt       # Detailed metrics
├── README.md                         # Project overview
├── Technical_Report.md               # Full documentation
└── requirements.txt                  # Dependencies
```

---

##  What Each Notebook Cell Does

**Cell 1-2:** Import libraries and load dataset  
**Cell 3-4:** Data exploration and preprocessing  
**Cell 5-6:** Label encoding for categorical features  
**Cell 7:** Separate features (X) and labels (y)  
**Cell 8:** Train Random Forest model (~45 seconds)  
**Cell 9-10:** Make predictions and evaluate  
**Cell 11:** Generate confusion matrix  
**Cell 12:** Save trained model  

---

##  Using the Pre-trained Model

If you don't want to retrain, load the existing model:
```python
import pickle

# Load pre-trained model
model = pickle.load(open('models/ids_random_forest.pkl', 'rb'))

# Make predictions on new data
predictions = model.predict(X_new)
```

---

##  Expected Output

After running all cells, you should see:
```
 Data loaded successfully!
Training data: 175341 rows, 45 columns
Testing data: 82332 rows, 45 columns

 Training complete!

 ACCURACY: 87.27%

 ATTACK DETECTION:
   Caught: 44673 / 45332 = 98.5%
   
 Confusion matrix saved to: results/confusion_matrix.png
 Trained model saved to: models/ids_random_forest.pkl
```

---

##  Troubleshooting

### Problem: "ModuleNotFoundError: No module named 'sklearn'"

**Solution:** Activate virtual environment and install dependencies:
```bash
venv\Scripts\activate
pip install -r requirements.txt
```

---

### Problem: "FileNotFoundError: data/UNSW_NB15_training-set.csv"

**Solution:** Download dataset files and place in `data/` folder (see Step 4)

---

### Problem: Seaborn not found

**Solution:**
```bash
pip install seaborn
```

---

### Problem: Kernel not found in Jupyter

**Solution:** Install ipykernel:
```bash
pip install ipykernel
python -m ipykernel install --user --name=venv
```

---

##  Verification

To verify everything works:

1. **Check dataset loaded:**
```python
   print(train.shape)  # Should show (175341, 45)
```

2. **Check model trained:**
```python
   print(robot)  # Should show RandomForestClassifier object
```

3. **Check accuracy:**
```python
   print(f"Accuracy: {accuracy*100:.2f}%")  # Should show ~87%
```

---

##  Viewing Results

**Confusion Matrix:**
- Open `results/confusion_matrix.png`

**Performance Metrics:**
- Open `results/performance_metrics.txt`

**Full Analysis:**
- Read `Technical_Report.md`

---

##  Tips

- **First time running:** Expect 2-3 minutes for training
- **Subsequent runs:** Use pre-trained model (instant predictions)
- **Memory:** Project uses ~2-3 GB RAM during training
- **CPU:** Uses all available cores (`n_jobs=-1`)

---

##  Re-running Experiments

To retrain with different parameters:
```python
from sklearn.ensemble import RandomForestClassifier

# Create model with custom parameters
robot = RandomForestClassifier(
    n_estimators=200,      # More trees
    max_depth=20,          # Limit tree depth
    random_state=42
)

# Train
robot.fit(X_train, y_train)
```

---

##  Support

If you encounter issues:
1. Check Python version: `python --version` (should be 3.10+)
2. Check virtual environment is activated (see `(venv)` in terminal)
3. Verify all files are in correct directories
4. Review error messages carefully

---

##  Success Checklist

- [ ] Virtual environment created and activated
- [ ] Dependencies installed without errors
- [ ] Dataset files present in `data/` folder
- [ ] Jupyter notebook opens successfully
- [ ] All cells run without errors
- [ ] Accuracy shows ~87%
- [ ] Confusion matrix image created
- [ ] Model file saved in `models/` folder

If all checked → You're ready to explore and modify! 🎉

---

**Estimated Total Time:** 10-15 minutes (first-time setup)

**Subsequent Runs:** <5 minutes