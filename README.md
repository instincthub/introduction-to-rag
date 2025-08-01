# RAG (Retrieval-Augmented Generation) Project

This project implements a Retrieval-Augmented Generation system using LangChain, OpenAI, and Pinecone for document processing and question answering.

## Prerequisites

- Python 3.8 or higher (Recommended: Python 3.10 - 3.12)
- OpenAI API key
- Pinecone API key

## Installation

### Linux

1. **Check Python version:**
```bash
python3 --version
```

2. **Create a virtual environment:**
```bash
# If you have Python 3.13 specifically:
python3.13 -m venv venv

# Or use the default Python 3:
python3 -m venv venv
```

3. **Activate the virtual environment:**
```bash
source venv/bin/activate
```

4. **Install dependencies:**
```bash
pip install --upgrade pip
```
```bash
pip install -r requirements.txt
```

### Windows

1. **Check Python version:**
```cmd
python --version
```

2. **Find Python installation path:**
```cmd
# Show all Python executables in PATH
where python

# Get the full path of current Python interpreter
python -c "import sys; print(sys.executable)"

# List all installed Python versions with paths (using Python Launcher)
py -0p

# Get path for a specific Python version
py -3.13 -c "import sys; print(sys.executable)"
```

3. **Create a virtual environment:**
```cmd
# Option 1: Use default python command
python -m venv venv

# Option 2: Use Python Launcher (py) with specific version
py -3.13 -m venv venv

# Option 3: Use full path to specific Python version
C:\Python313\python.exe -m venv venv

# Option 4: If you have multiple Python versions, use py to list them
py -0  # Lists installed Python versions
py -0 flag  # Lists all installed Python versions with their paths.
py -3.11 -m venv venv  # Use Python 3.11
py -3.12 -m venv venv  # Use Python 3.12
```

4. **Activate the virtual environment:**
```cmd
venv\Scripts\activate
```

5. **Install dependencies:**
```cmd
pip install -r requirements.txt
```

## Configuration

1. Create a `.env` file in the project root directory:
```
OPENAI_API_KEY=your_openai_api_key_here
PINECONE_API_KEY=your_pinecone_api_key_here
PINECONE_ENVIRONMENT=your_pinecone_environment
PINECONE_INDEX_NAME=your_pinecone_index_name
```

2. Place your PDF documents in the `documents/` directory

## Usage

1. Ensure your virtual environment is activated
2. Run the Jupyter notebook:
```bash
jupyter notebook rag.ipynb
```

## Deactivating the Virtual Environment

### Linux
```bash
deactivate
```

### Windows
```cmd
deactivate
```