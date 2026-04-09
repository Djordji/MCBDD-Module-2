# Factor Analysis

This notebook provides a introduction to Factor Analysis, a dimensionality reduction technique used to identify underlying latent variables (factors) that explain the correlations among observed variables.
## What is Factor Analysis?

Factor Analysis assumes that observed variables are linear combinations of unobserved latent factors. It helps:

* Reduce data dimensionality
* Identify underlying constructs
* Detect latent patterns in data

## Setup

### Prerequisites

* Python 3.10+
* pip (Python package manager)

### Create a Virtual Environment

**On Windows:**

```bash
python -m venv venv
venv\Scripts\activate.bat
```

**On macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Requirements

```bash
pip install -r requirements.txt
```

Or install individually:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Using with Jupyter Notebook

### Option 1: Install ipykernel in your virtual environment

```bash
pip install ipykernel
python -m ipykernel install --user --name=venv
```

Then select your kernel in Jupyter:

1. Open Jupyter Notebook
2. Go to **Kernel** → **Change kernel**
3. Select `venv`

### Option 2: Use notebook within the environment

```bash
pip install jupyter
jupyter notebook
```

## Running the Notebook

```bash
jupyter notebook "MCBDD Module 2.ipynb"
```