# Market Mood Moves: Sentiment Driven Stock Prediction

## Week 1: Get comfortable with the tools

**Mentor:** Malla Jaswanth Narayana  
**Co-mentor:** Bhargava Addepalli

Can the sentiment in financial news help us understand stock-market movements? Over four weeks, we will explore this question using Python, text analysis, and a simple historical strategy evaluation.

Week 1 introduces the building blocks. Learn what each library does, run short examples, and explain what the outputs mean.

## Your three resources

1. **`week_1_reading.pdf`** — an introduction to the project, Python, NumPy, Pandas, Matplotlib, Seaborn, and the components we will connect later.
2. **This README** — overview, setup, and how to work through the material.
3. **`week_1_notebook.ipynb`** — short examples with explanations and small things to try.

## What you will learn

- Python variables, lists, indexing, and imports.
- NumPy arrays, simple calculations, and summary statistics.
- Pandas DataFrames, selection, missing-value checks, and derived columns.
- The difference between a stock price and its percentage return.
- Basic plots with Matplotlib and Seaborn.
- Where data collection, cleaning, sentiment analysis, strategy rules, and backtesting fit in our project.

## Setup

### Google Colab: quickest way to start

Open [Google Colab](https://colab.research.google.com/), choose **File → Upload notebook**, and upload `week_1_notebook.ipynb`. Run the cells from top to bottom. Colab normally includes all four libraries.

If a library import fails, run this in a new code cell, then retry:

```python
!pip install numpy pandas matplotlib seaborn
```

### Local computer

With Python 3.11 or newer installed, create a virtual environment from the extracted folder:

```bash
python -m venv .venv
```

Activate it on macOS/Linux with `source .venv/bin/activate`, or on Windows Command Prompt with `.venv\Scripts\activate.bat`. Use `python3` instead of `python` if that is your system's command. Then run:

```bash
python -m pip install numpy pandas matplotlib seaborn notebook
python -m notebook
```

Open `week_1_notebook.ipynb` and run the cells in order.

## How to use this week

Read the PDF first, then work through the notebook one cell at a time. Run the small examples, change a value or condition, and observe what happens. The notebook also demonstrates saving and reloading a practice CSV.


## How this connects to the full project

| Stage | What it contributes | When |
|---|---|---|
| Python and library basics | Read, calculate, and visualise | Week 1 |
| Data collection and cleaning | Prepare real prices and text | Introduced now; developed later |
| Sentiment analysis | Score positive, negative, or neutral text | Week 2 |
| Price trends and strategy rules | Turn features into a testable decision rule | Week 3 |
| Backtesting and evaluation | Compare historical outcomes and benchmarks | Week 4 |

By the end of Week 1, aim to read and modify the short examples and describe each stage in your own words. We are building toward one project, not collecting separate weekly assignments.
