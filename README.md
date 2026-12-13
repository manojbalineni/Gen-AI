<div align="center">

# 🐍 Python → 📊 Data Science → 🤖 Machine Learning

### A hands-on, step-by-step learning journey from Python basics to ML-ready data pipelines

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Status](https://img.shields.io/badge/status-🚧%20in%20progress-yellow)

</div>

---

## 📖 About This Repository

This repository records my progress through **Python, Data Science and Machine Learning**. Each numbered folder is one module of the learning path. Modules contain:

- 📓 **Jupyter notebooks** with concepts explained alongside runnable code
- 📝 **Assignments**: small real-world problems solved with what the module taught
- 🛠️ **Mini apps and projects** that put the concepts into practice
- 📂 **Datasets** used for hands-on exploration

> 🚧 **This is an ongoing process.** New modules, notebooks and projects are added as I learn. Expect things to grow, change and get refactored over time.

---

## 🗺️ Learning Roadmap

```text
 🐍 Python Basics ─► 🧱 OOP ─► 🔢 NumPy ─► 🐼 Pandas ─► 📈 Visualisation ─► 🗄️ Databases
                                                                                   │
 🤖 Machine Learning (next) ◄─ 🧪 Feature Engineering ◄─ 📐 Statistics ◄─ 🚀 Streamlit + Project
```

| # | Module | Focus | Status |
|:-:|--------|-------|:------:|
| 01 | 🐍 [Python Fundamentals](./01_Python) | Syntax, data types, control flow, functions, files, exceptions | ✅ |
| 02 | 🧱 [Object-Oriented Python](./02_Python_OOPS) | Classes, inheritance, abstraction, decorators, dunder methods | ✅ |
| 03 | 🔢 [NumPy](./03_Numpy) | Arrays, reshaping, indexing, vectorised math | ✅ |
| 04 | 🐼 [Pandas](./04_Pandas) | Series, DataFrames, text, categorical and date handling | ✅ |
| 05 | 📈 [Data Visualisation](./05_Data_Visualisation) | Matplotlib and Seaborn on a real retail dataset | ✅ |
| 06 | 🗄️ [Databases](./06_Database) | SQLite (SQL) and MongoDB (NoSQL) with Python | ✅ |
| 07 | 🚀 [Streamlit](./07_Streamlit) | Building interactive web UIs in pure Python | ✅ |
| 08 | 📚 [Project: Smart PDF Manager](./08_Project/doc-management) | Full-stack Streamlit + SQLite + PyMuPDF app | 🚧 |
| 09 | 📐 [Statistics](./09_Statistics) | Descriptive stats, skewness, correlation, probability | 🚧 |
| 10 | 🧪 [Feature Engineering](./10_Feature_Engineering) | Missing data, outliers, scaling, encoding, feature selection | 🚧 |
| 🔜 | 🤖 Machine Learning | Model building on top of the engineered features | ⏳ Planned |

**Legend:** ✅ Completed · 🚧 In progress · ⏳ Planned

---

## 📚 Module Breakdown

<details>
<summary><b>🐍 01 · Python Fundamentals</b>: 10 notebooks + 2 assignments</summary>

<br>

| Notebook | Topics |
|----------|--------|
| `01_Basics_01` | Variables, type casting, arithmetic operators |
| `02_Basics_02` | Relational, assignment, logical and bitwise operators; conditional statements |
| `03_Basics_03` | Input/output functions, control flow, intro to loops |
| `04_Basics_04` | Non-primitive types: lists, dictionaries, tuples, sets |
| `05_String_Methods` | Built-in string manipulation methods |
| `06_Loops` | `for` / `while` loops in depth |
| `07_Functions` | Functions, variable scope, `*args` / `**kwargs`, keyword arguments |
| `08_Library` | Working with the `os` module |
| `09_File_operations` | Reading, writing and managing files (see `demo_files/`) |
| `10_Exception_Handling` | `try` / `except` / `finally` and handling errors cleanly |

**📝 Assignments**
- **Assignment 1:** access-code validator, breakfast checker, smart-home energy saver, pizza bill calculator, traffic-light logic
- **Assignment 2:** smart attendance logger (sets), restaurant bill splitter, wardrobe organiser, e-commerce discount engine, contact-book search

</details>

<details>
<summary><b>🧱 02 · Object-Oriented Python</b>: 9 notebooks + 1 assignment</summary>

<br>

| Notebook | Topics |
|----------|--------|
| `1_Python_OOPS` | Why OOP? A banking-system example: from dictionaries to classes |
| `2_Python_OOPS` | Encapsulation; single, multilevel and multiple inheritance; method overriding; abstraction (`abc`) |
| `3_Python_OOPS` | Polymorphism; creating and importing custom modules (`summation.py`) |
| `4_time_module_fstring` | The `time` module and f-string formatting |
| `5_Decarators` | Decorators from first principles to real use cases (e.g. timing functions) |
| `6_Static_Variables` | Class/static variables and static methods |
| `7_Special_Methods` / `8_Special_methods` | Dunder methods (`__add__`, `__str__`, …) and the `@property` decorator |
| `9_Special_Functions` | `map`, `filter`, list comprehensions, dict comprehensions |

**📝 Assignment:** *Data Science Batch Management System*, a class that manages students for each batch instance.

</details>

<details>
<summary><b>🔢 03 · NumPy</b>: 4 notebooks</summary>

<br>

- **Array creation:** `arange`, `linspace`, `zeros`, `ones`, `full`, `eye`, `empty`, `random`
- **Array attributes:** `shape`, `ndim`, `dtype`, `itemsize`, `nbytes`, `T`
- **Reshaping:** `reshape`, `ravel`, `flatten`, `resize`, `squeeze`
- **Indexing:** slicing, 2D indexing, boolean and fancy indexing, `np.where`
- **Operations:** element-wise math, aggregations, sorting/searching/counting, `np.char` string functions
- ⚡ Performance comparison: Python lists vs NumPy arrays

</details>

<details>
<summary><b>🐼 04 · Pandas</b>: 4 notebooks · 🚢 Titanic dataset</summary>

<br>

- **Series:** creating them from lists, dicts and NumPy arrays; attributes; indexing
- **DataFrames:** construction, accessing data, loading real CSVs
- **Selection:** conditional filtering, row/column slicing, `reset_index`, `set_index` vs `reindex`
- **Transformation:** iteration, custom-logic columns, sorting
- **Text data:** split, strip, find, and other `.str` accessors
- **Categorical data** and **date/time functionality**, including date arithmetic

</details>

<details>
<summary><b>📈 05 · Data Visualisation</b>: 2 notebooks · 🛒 Online Retail II dataset</summary>

<br>

- **Matplotlib:** data cleaning and feature engineering on retail sales, line plots, subplots, saving figures (e.g. `monthly_revenue_plot.jpg`)
- **Seaborn:** statistical plots, including box plots

</details>

<details>
<summary><b>🗄️ 06 · Databases</b>: 2 notebooks</summary>

<br>

- **SQLite (`sqlite3`):** connecting, creating tables, `execute`, `fetchone` / `fetchall` (`student_1.db`)
- **MongoDB (`pymongo`):** CRUD operations (`insert_one`, `find`, `update_many`, `delete_many`)

</details>

<details>
<summary><b>🚀 07 · Streamlit</b>: 2 apps</summary>

<br>

- `app.py`: a minimal demo with title, text input, button and date picker
- `streamlit_learn.py`: a tour of layouts (tabs, columns, containers), input widgets, link buttons and page config

</details>

<details>
<summary><b>📐 09 · Statistics</b>: 4 notebooks</summary>

<br>

- **Descriptive statistics:** mean, median, mode, variance, standard deviation, percentiles
- **Shape of data:** skewness and kurtosis (`scipy.stats`)
- **Correlation:** `np.corrcoef` and a correlation heatmap on the Titanic dataset
- **Probability:** probability density functions; the Bernoulli distribution

</details>

<details>
<summary><b>🧪 10 · Feature Engineering</b>: 2 notebooks · 🏠 House Prices dataset</summary>

<br>

An end-to-end feature engineering workflow on the Kaggle **House Prices: Advanced Regression Techniques** dataset:

| Stage | Techniques |
|-------|------------|
| 🧹 Cleaning | Dropping irrelevant columns |
| ❓ Missing data | Mean/median/mode filling (`fillna`) and `KNNImputer` |
| 📦 Outliers | IQR / box plots, `Winsorizer` (feature-engine), log, sqrt and cube-root transforms, Q-Q plots, Shapiro–Wilk test |
| 📏 Scaling | `StandardScaler`, `MinMaxScaler`, `RobustScaler` |
| 🔤 Encoding | Label, Ordinal, One-Hot, Target and Frequency/Count encoding |
| 🎯 Feature selection | Forward selection, backward elimination (`statsmodels` OLS), Recursive Feature Elimination (RFE) |

</details>

---

## ⭐ Featured Project: Smart PDF Document Manager

> 📍 [`08_Project/doc-management`](./08_Project/doc-management) · 🚧 *Work in progress*

A **Streamlit** web app for uploading, organising, searching and reading lecture PDFs. It uses a layered architecture (UI → Services → Repository → Database).

### ✨ Features

| Feature | Status |
|---------|:------:|
| 📤 Upload PDFs with tags, description and lecture date | ✅ |
| 🖼️ Auto-generate a thumbnail from the first page | ✅ |
| 📄 Convert every page to a high-resolution image | ✅ |
| 🗃️ Persist metadata in SQLite | ✅ |
| 🔍 Search documents by tag or lecture date | 🚧 |
| 📖 In-app page-by-page reader with next/previous navigation | 🚧 |
| 📊 Reading-progress tracking (unique pages visited) | 🚧 |
| 📈 Analytics dashboard | ⏳ |

### 🏗️ Architecture

```text
┌─────────────────────────────┐
│   app/main.py  (Streamlit)  │  ◄── UI: Upload · Search & View · Analytics tabs
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  core/services.py           │  ◄── Business logic (DocumentService)
│  core/analytics.py          │  ◄── Page-visit tracking (AnalyticsService)
├─────────────────────────────┤
│  core/file_manager.py       │  ◄── Saves uploaded PDFs with timestamps
│  core/thumbnail.py          │  ◄── First-page thumbnail + page count (PyMuPDF)
│  core/reader.py             │  ◄── PDF → PNG page images (PyMuPDF)
│  core/models.py             │  ◄── Document model
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  db/repository.py           │  ◄── CRUD queries
│  db/database.py             │  ◄── SQLite setup: documents, page_visits
└──────────────┬──────────────┘
               ▼
     data/documents.db   +   storage/{pdfs, thumbnails}
```

### 🔧 Known To-Dos
- [ ] Return the search results from `DocumentService.search_document`
- [ ] Fix the `slected_doc` typo in the reader-mode session state
- [ ] Fix the `distnict` SQL typo and the one-element tuple parameter in `get_unique_pages_viewed`
- [ ] Build the Analytics tab

---

## 🧰 Tech Stack

| Category | Tools |
|----------|-------|
| 💻 Language | Python 3 |
| 📓 Environment | Jupyter Notebook, VS Code |
| 🔢 Numerical computing | NumPy, SciPy |
| 🐼 Data wrangling | Pandas |
| 📈 Visualisation | Matplotlib, Seaborn |
| 🤖 ML and stats | scikit-learn, statsmodels, feature-engine, category_encoders |
| 🗄️ Databases | SQLite, MongoDB (PyMongo) |
| 🌐 Web apps | Streamlit |
| 📄 PDF processing | PyMuPDF |

---

## 📂 Repository Structure

```text
Python DS ML/
├── 01_Python/                 🐍 Core Python notebooks + assignments + demo files
├── 02_Python_OOPS/            🧱 OOP, decorators, special methods
├── 03_Numpy/                  🔢 NumPy arrays and operations
├── 04_Pandas/                 🐼 Pandas + titanic.csv
├── 05_Data_Visualisation/     📈 Matplotlib & Seaborn + online_retail_II.xlsx
├── 06_Database/               🗄️ SQLite & MongoDB
├── 07_Streamlit/              🚀 Streamlit demo apps
├── 08_Project/
│   └── doc-management/        📚 Smart PDF Document Manager
├── 09_Statistics/             📐 Statistics & probability
├── 10_Feature_Engineering/    🧪 Feature engineering pipeline
├── datasets/
│   └── house-prices-advanced-regression-techniques/   🏠 Kaggle dataset
└── README.md
```

---

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/manojbalineni/Python.git
cd Python
```

### 2️⃣ Create and activate a virtual environment

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

```powershell
# Windows
python -m venv .venv
.venv\Scripts\activate
```

### 3️⃣ Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install jupyter numpy pandas scipy matplotlib seaborn openpyxl \
    scikit-learn statsmodels feature-engine category_encoders \
    pymongo streamlit pymupdf
```

> 💡 The MongoDB notebook needs a running MongoDB instance (local or Atlas).

### 4️⃣ Explore the notebooks

```bash
jupyter notebook
```

Start at `01_Python` and work through the modules in order. 🧭

### 5️⃣ Run the Streamlit demos

```bash
cd 07_Streamlit
streamlit run streamlit_learn.py
```

### 6️⃣ Run the Smart PDF Document Manager

```bash
cd 08_Project/doc-management
streamlit run app/main.py
```

> ⚠️ Run it from the `doc-management` folder so the relative SQLite path (`data/documents.db`) resolves correctly.

---

## 📊 Datasets

| Dataset | Location | Used in |
|---------|----------|---------|
| 🚢 Titanic | `04_Pandas/titanic.csv` (+ GitHub raw URL) | Pandas, Statistics |
| 🛒 Online Retail II | `05_Data_Visualisation/online_retail_II.xlsx` | Data Visualisation |
| 🏠 House Prices (Kaggle) | `datasets/house-prices-advanced-regression-techniques/` | Feature Engineering |
| 🎓 Student DB | `06_Database/student_1.db` | SQLite |

---

## 🛣️ What's Next

- [x] Python fundamentals and OOP
- [x] NumPy, Pandas and visualisation
- [x] Databases and Streamlit
- [ ] 🚧 Finish the Smart PDF Document Manager
- [ ] 🚧 Statistics: hypothesis testing and more distributions
- [ ] 🚧 Feature engineering: more selection techniques
- [ ] ⏳ Machine Learning: supervised and unsupervised models
- [ ] ⏳ Deep Learning and Generative AI

---

## 🤝 Contributing

This is primarily a personal learning repo, but suggestions are welcome! 🙌

- 🐛 Spot a bug or typo? Open an issue.
- 💡 Have a better explanation or example? Submit a pull request.
- ⭐ Find it useful? Give the repo a star!

---

<div align="center">

**📌 Learning in public, one notebook at a time.**

*Last updated: December 2026*

</div>
