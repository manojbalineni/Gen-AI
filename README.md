# Gen-AI Learning Repository

A hands-on learning workspace for building a strong foundation in Python, data analysis, databases, visualization, statistics, feature engineering, Streamlit, and small applied projects.

The repository contains Jupyter notebooks, Python scripts, datasets, database examples, and an end-to-end document management application built with Streamlit.

## Learning Path

| Module | Focus | Materials |
| --- | --- | --- |
| 01 | Python fundamentals | [Notebooks](./01_Python) |
| 02 | Object-oriented Python | [Notebooks](./02_Python_OOPS) |
| 03 | NumPy and vectorized computing | [Notebooks](./03_Numpy) |
| 04 | Pandas and tabular data analysis | [Notebooks](./04_Pandas) |
| 05 | Matplotlib and Seaborn | [Notebooks](./05_Data_Visualisation) |
| 06 | SQLite and MongoDB | [Notebooks](./06_Database) |
| 07 | Streamlit applications | [Applications](./07_Streamlit) |
| 08 | Smart PDF document manager | [Project](./08_Project/doc-management) |
| 09 | Statistics and probability | [Notebooks](./09_Statistics) |
| 10 | Feature engineering | [Notebooks](./10_Feature_Engineering) |

## Featured Project: Smart PDF Document Manager

The project in [`08_Project/doc-management`](./08_Project/doc-management) is a Streamlit application for organizing PDF documents.

**Features**

- Upload PDF files
- Store document metadata and tags
- Search documents by tag or lecture date
- Generate PDF thumbnails
- Convert PDF pages into viewable images
- Track page visits and reading progress
- Use SQLite for document and analytics storage

```text
08_Project/doc-management/
├── app/
│   └── main.py          # Streamlit interface
├── core/
│   ├── analytics.py     # Page analytics
│   ├── file_manager.py  # PDF storage
│   ├── models.py        # Document model
│   ├── reader.py        # PDF-to-image conversion
│   ├── services.py      # Business logic
│   └── thumbnail.py     # Thumbnail generation
├── db/
│   ├── database.py      # SQLite initialization
│   └── repository.py    # Database operations
├── data/
│   └── documents.db     # SQLite database
└── storage/
    ├── pdfs/            # Uploaded PDFs and rendered pages
    └── thumbnails/      # Generated thumbnails
```

## Repository Structure

```text
Gen-AI/
├── 01_Python/
├── 02_Python_OOPS/
├── 03_Numpy/
├── 04_Pandas/
├── 05_Data_Visualisation/
├── 06_Database/
├── 07_Streamlit/
├── 08_Project/
├── 09_Statistics/
├── 10_Feature_Engineering/
├── datasets/
│   └── house-prices-advanced-regression-techniques/
└── README.md
```

## Technologies

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Streamlit
- SQLite
- MongoDB
- PyMuPDF

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/manojbalineni/Gen-AI.git
cd Gen-AI
```

### 2. Create a virtual environment

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows**

```powershell
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install the core dependencies

```bash
python -m pip install --upgrade pip
python -m pip install jupyter notebook numpy pandas matplotlib seaborn streamlit pymupdf
```

Additional libraries used by individual notebooks or examples may need to be installed separately.

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open a notebook from any numbered module to follow the examples and exercises.

### 5. Run the Streamlit demo

```bash
cd 07_Streamlit
streamlit run app.py
```

### 6. Run the document manager

Run the app from the project directory so that SQLite and storage paths resolve correctly:

```bash
cd 08_Project/doc-management
streamlit run app/main.py
```

The application stores files and metadata under `storage/` and `data/` within the project directory.

## Datasets

The [`datasets`](./datasets) directory contains the House Prices: Advanced Regression Techniques dataset used for data analysis exercises.

Notebooks also include or reference datasets and database files stored alongside them.

## Contributing

Contributions are welcome. Good ways to contribute include:

- Improving notebook explanations
- Adding exercises or examples
- Fixing code or documentation
- Adding a small project or dataset

Please open an issue for a substantial change before submitting a pull request.
