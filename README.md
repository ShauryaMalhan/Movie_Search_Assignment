# **Movie Plot Semantic Search**

**Author:** Shaurya Malhan (221020448, DSAI)

This project implements a semantic search system for movie plots using the `SentenceTransformers` library (`all-MiniLM-L6-v2` model). It encodes movie plot descriptions into embeddings and retrieves the most relevant movies for a given query using cosine similarity.

---

## **Features**
- Semantic search based on pre-trained sentence embeddings  
- Cosine similarity scoring (normalized between 0 and 1)  
- Lightweight movie dataset (`movies.csv`) for demonstration  
- Command-line interface (CLI) for quick queries  
- Built-in unit tests to verify the search functionality  

---

## **Files in This Repository**
- `movie_search.py` – Core module for semantic search  
- `movies.csv` – Sample dataset containing movie titles and plots  
- `tests/test_movie_search.py` – Unit tests for the search module  
- `requirements.txt` – Python dependencies  
- `README.md` – Project documentation  

---

## **Requirements**
- Windows operating system  
- Python 3.9 or later  
- Git  

---

## **Setup Instructions (Windows)**

### 1. Clone the Repository
```powershell
git clone https://github.com/your-username/Movie_Search_Assignment.git
cd movie-search-assignment

## Create and Activate Virtual Environment

- Windows (PowerShell):
```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

## Install Dependencies
```bash
pip install -r requirements.txt
```

## How to Run
Run a query directly from the terminal using the CLI:
```bash
python movie_search.py --query "spy thriller in Paris" --top-n 3
```
This prints a concise table with `title` and `similarity`.

## Run Unit Tests
```bash
python -m unittest tests/test_movie_search.py -v
```

## Notes
- Model used: `sentence-transformers/all-MiniLM-L6-v2`
- Similarity metric: cosine similarity (scaled to 0..1)

## Example
```bash
python movie_search.py --query "spy thriller in Paris" --top-n 2
```
Expected: `Spy Movie` ranks at the top.

## Troubleshooting
- First run downloads the model; ensure internet access.
- If activation fails, run with your venv Python directly:
```bash
./venv/bin/python movie_search.py --query "spy thriller in Paris" --top-n 3
```
