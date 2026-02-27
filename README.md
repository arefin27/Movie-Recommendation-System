# 🎬 Movie Recommendation System

A content-based movie recommendation system built using Natural Language Processing (NLP) techniques.  
This project recommends the top 5 similar movies based on textual features like genres, overview, keywords, cast, and crew.

---

## 📌 Project Overview

The goal of this project is to:

- Merge two movie datasets  
- Perform feature selection  
- Clean and preprocess textual data  
- Convert text into vectors  
- Calculate similarity between movies  
- Recommend the top 5 similar movies based on cosine similarity  

---

## 📂 Dataset Merging

- Two datasets were merged into a single dataframe.  
- The merging was done using a common key (`id`).  

---

## 🎯 Feature Selection

### Initially Considered Features

- `genres`  
- `id`  
- `keywords`  
- `title`  
- `overview`  
- `popularity`  
- `production_companies`  
- `production_countries`  
- `runtime`  
- `vote_average`  
- `cast`  
- `crew`  

### Final Selected Features (Used in Model)

Only textual features were used because numerical features were not suitable for the NLP pipeline:

- `genres`  
- `id`  
- `keywords`  
- `title`  
- `overview`  
- `cast`  
- `crew`  

---

## 🛠 Data Preprocessing

### 1️⃣ Converting Stringified Lists to Actual Lists

- Many columns were stored as dictionaries inside string-formatted lists.  
- Used Python's `ast.literal_eval()` to convert strings into proper Python lists.  
- A helper function was created to extract the required information.  

---

### 2️⃣ Extracting Important Information

- From `cast`, only the **top 3 actors** were selected.  
- From `crew`, only the **director** was extracted.  
- The `overview` column (string) was converted into a list.  

---

### 3️⃣ Cleaning Text

- Removed spaces between words in names to avoid treating similar names differently.  
- Converted all text to lowercase.  
- Merged selected columns into a new column called **`tags`**.  

#### The `tags` Column Includes:

- `genres`  
- `overview`  
- `keywords`  
- `cast` (top actors)  
- `crew` (director)  

After merging:
- Converted the list into a single string.  

---

## 🧠 Text Vectorization

Since text cannot be compared directly, it must be converted into numerical vectors.

### Bag of Words Approach

- Created a matrix:
  - Rows → Movies  
  - Columns → Words  
  - Values → Frequency of each word in that movie  
- Removed English stopwords (words that do not add meaningful context).  

### Used:

```python
from sklearn.feature_extraction.text import CountVectorizer

cv = CountVectorizer(max_features=5000, stop_words='english')
vectors = cv.fit_transform(new_df['tags']).toarray()
