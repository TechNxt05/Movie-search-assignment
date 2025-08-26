# 🎬 Movie Search Engine

A lightweight semantic search engine built for movie plots using the **SentenceTransformers** model (`all-MiniLM-L6-v2`). It enables users to find movies through natural language queries by comparing semantic similarity between the query and the plot descriptions.

---

## 🚀 Key Features
- **Semantic Understanding**: Goes beyond keyword matching by interpreting the meaning of queries.  
- **Similarity Scoring**: Uses cosine similarity for ranking relevance.  
- **Simple API**: Intuitive Python functions for quick integration.  
- **Scalable**: Easily expandable with larger or custom datasets.  

---

## 📂 Repository Layout

```
movie-search-assignment/
│
├── movie_search.py             # Core implementation of the search logic
├── movies.csv                  # Sample dataset with movie plots
├── requirements.txt            # List of required packages
├── tests/test_movie_search.py  # Unit tests for validation
├── README.md                   # Documentation
└── venv/                       # Virtual environment (created locally)
```

---

## ⚙️ Setup Guide

### Requirements
- Python **3.9+**
- pip (Python package manager)

### Installation Steps
1. **Get the code**  
   Clone or download this repository and move into the directory:
   ```bash
   cd movie-search-assignment
   ```

2. **Create a virtual environment**  
   ```bash
   python3 -m venv venv
   ```
   - On macOS/Linux: `source venv/bin/activate`  
   - On Windows: `venv\Scripts\activate`

3. **Install dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

---

## 💡 Usage Examples

### Python API
```python
from movie_search import search_movies

results = search_movies("spy thriller in Paris", top_n=3)
print(results)
```

### Command-Line Demo
```bash
python movie_search.py
```
This runs a built-in example query: *"spy thriller in Paris"*.

---

## 📖 API Reference

**`search_movies(query, top_n=5)`**  
Finds movies relevant to a natural language query.

- **Parameters**
  - `query` *(str)*: Natural language description of the movie.  
  - `top_n` *(int, default=5)*: Number of results to return.  

- **Returns**  
  A pandas DataFrame with:
  - `title` – Movie title  
  - `plot` – Plot description  
  - `similarity` – Relevance score (0 to 1)  

**Example**
```python
results = search_movies("romantic comedy in New York", top_n=2)
print(results.head())
```

---

## 🧪 Running Tests
Use the built-in unit tests to confirm functionality:
```bash
python -m unittest tests/test_movie_search.py -v
```
The tests check:
- Output format (DataFrame + correct columns)  
- Proper result count  
- Similarity score validity (0–1 range)  
- Query relevance  

---

## 📊 Example Output

```
Query: 'spy thriller in Paris'

              title                                               plot  similarity
0         Spy Movie  A spy navigates intrigue in Paris to stop a t...    0.769684
1  Romance in Paris  A couple falls in love in Paris under romant...    0.388030
2      Action Flick  A high-octane chase through New York with exp...    0.256777
```

---

## ⚙️ How It Works
1. Load dataset from **movies.csv**  
2. Generate embeddings for movie plots using `all-MiniLM-L6-v2`  
3. Encode user query into an embedding  
4. Compare with cosine similarity  
5. Return ranked list of results  

---

## 📌 Technical Details
- **Model**: `all-MiniLM-L6-v2` (SentenceTransformers)  
- **Similarity**: Cosine similarity  
- **Libraries**:  
  - `sentence-transformers`  
  - `pandas`  
  - `scikit-learn`  
  - `numpy`  

---

## 🎥 Dataset
The sample `movies.csv` file includes:
- *Spy Movie*: Spy thriller set in Paris.  
- *Romance in Paris*: Romantic love story in Paris.  
- *Action Flick*: Fast-paced New York chase with explosions.  

You can expand it by adding more rows with `title` and `plot`.

---

## 📈 Performance
- **Fast** – Lightweight model, quick inference.  
- **Accurate** – Strong semantic matching for short descriptions.  
- **Deployable** – Optimized for local environments.  

---

## 🤝 Contributing
Ways to extend the project:
1. Add new movies to `movies.csv`.  
2. Try alternative transformer models.  
3. Experiment with new similarity measures.  
4. Add preprocessing (e.g., stopword removal, stemming).  

---

## 📜 License
This project is part of the **AI Systems Development** coursework and is intended for **educational use**.  
