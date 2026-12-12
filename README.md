# Gen-AI Learning Journey 🚀

My hands-on notes, notebooks, and practice code while learning **Generative AI**. I'm starting with the Python and data-science foundations (Python, OOP, NumPy, Pandas, visualisation, databases, statistics, and feature engineering) and building up to LLMs, RAG, and agents.

## 📌 About

This repository tracks my progress through a Gen AI course. Each numbered folder covers one topic, in the order I learned it. I add new folders as I finish new modules.

## 📂 Repository Structure

```
Gen-AI/
├── .vscode/                    # VS Code workspace settings
├── 01_Python/                  # Python fundamentals
├── 02_Python_OOPS/             # Object-Oriented Programming in Python
├── 03_Numpy/                   # NumPy arrays and numerical computing
├── 04_Pandas/                  # Pandas for data analysis
├── 05_Data_Visualisation/      # Matplotlib and Seaborn plots
├── 06_Database/                # SQLite and MongoDB with Python
├── 07_Streamlit/               # Building simple web apps with Streamlit
├── 08_Project/                 # Document management app (Streamlit + SQLite)
├── 09_Statistics/              # Descriptive statistics and distributions
├── 10_Feature_Engineering/     # Missing data, outliers, scaling, encoding
├── datasets/                   # Datasets used in the notebooks
└── README.md
```

## ✅ Progress Tracker

### Completed

- [x] **01 – Python**: syntax, data types, control flow, functions, and core concepts
- [x] **02 – Python OOPS**: classes, objects, inheritance, encapsulation, polymorphism
- [x] **03 – NumPy**: arrays, indexing, slicing, broadcasting, vectorized operations
- [x] **04 – Pandas**: Series, DataFrames, data cleaning, filtering, groupby, merging
- [x] **05 – Data Visualisation**: line, scatter, box, count plots, heatmaps, subplots (Matplotlib, Seaborn)
- [x] **06 – Database**: SQLite with `sqlite3`, MongoDB with `pymongo` (CRUD operations)
- [x] **07 – Streamlit**: building interactive web apps with Streamlit widgets
- [x] **08 – Project**: document management app with Streamlit, SQLite, and PDF processing
- [x] **09 – Statistics**: mean, median, variance, standard deviation, percentiles, skewness, kurtosis, correlation, distributions
- [x] **10 – Feature Engineering**: missing data imputation, outlier handling, feature scaling, data encoding

### Upcoming

- [ ] 11 – Machine Learning basics (Scikit-learn)
- [ ] 12 – Deep Learning fundamentals
- [ ] 13 – NLP basics
- [ ] 14 – Transformers and LLM fundamentals
- [ ] 15 – Prompt Engineering
- [ ] 16 – Embeddings and Vector Databases
- [ ] 17 – Retrieval-Augmented Generation (RAG)
- [ ] 18 – LangChain / LlamaIndex
- [ ] 19 – AI Agents and Tool Calling
- [ ] 20 – Building and deploying Gen AI apps

## 📝 What I've Learned So Far

**Python**
- Variables, data types, operators, conditionals, and loops
- Functions, modules, and file handling

**Python OOPS**
- Classes and objects, constructors, and methods
- Inheritance, polymorphism, encapsulation, and abstraction

**NumPy**
- Creating and reshaping n-dimensional arrays
- Fast numerical operations with vectorization and broadcasting

**Pandas**
- Loading and inspecting datasets (CSV, Excel)
- Handling missing and duplicate data
- Aggregation, grouping, sorting, and merging

**Data Visualisation**
- Cleaning a real retail dataset and creating a revenue column
- Line, scatter, box, and count plots, plus correlation heatmaps
- Subplots, and saving and exporting figures

**Database**
- Creating tables and running queries in SQLite from Python
- Insert, select, update, and delete operations in MongoDB with `pymongo`

**Streamlit**
- Building simple web apps with text inputs, buttons, and date pickers

**Project – Document Management App**
- Uploading and storing PDFs, generating page thumbnails with PyMuPDF
- Layered design: Streamlit UI, core services, and a SQLite repository layer
- Basic analytics on stored documents

**Statistics**
- Mean, median, variance, standard deviation, and degrees of freedom
- Percentiles, normal distribution, skewness, and kurtosis
- Correlation and probability density functions (Titanic dataset)

**Feature Engineering** (House Prices dataset)
- Handling missing data: dropping sparse columns, filtering by correlation, removing multicollinearity
- Imputation: mean, regression, KNN (`KNNImputer`), and iterative (`IterativeImputer`)
- Detecting outliers with IQR, Z-score, and modified Z-score; normality checks with the Shapiro-Wilk test and QQ plots
- Winsorization (capping extreme values) and log / power transforms
- Feature scaling: `StandardScaler`, `MinMaxScaler`, `RobustScaler`
- Data encoding: label, ordinal, one-hot, frequency, and target encoding

## 🧰 Tech Stack

- Python 3
- NumPy
- Pandas
- Matplotlib / Seaborn
- SciPy
- Scikit-learn
- SQLite / MongoDB
- Streamlit
- Jupyter Notebook / VS Code

## ⚙️ Getting Started

```bash
# Clone the repository
git clone https://github.com/manojbalineni/Gen-AI.git
cd Gen-AI

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# Install dependencies
pip install numpy pandas matplotlib seaborn scipy scikit-learn pymongo streamlit pymupdf openpyxl jupyter

# Launch Jupyter
jupyter notebook
```

Then open the notebook or script from any topic folder and run it.

## 🎯 Goal

To build a strong foundation in Python and data handling, then move on to building real-world Gen AI applications with LLMs, RAG, and agents.

## 📬 Contact

**Manoj Balineni**
GitHub: [@manojbalineni](https://github.com/manojbalineni)

⭐ Follow along as I keep learning and adding new modules!
