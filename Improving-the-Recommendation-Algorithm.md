# Improving the Recommendation Algorithm

## 🎯 Objective  
Refine the recommendation algorithm by aligning it with the most relevant business use case.

---

## 🔎 Key Features to Enrich the KNN Model

### 1. `Categories` → **Essential** for capturing genres/themes (**P1**)
- 2540 unique values  
- Nature: strings with multiple words  
- Recommended processing: **text embeddings**

### 2. `Published Date` → **Detect preferences for older vs. recent books** (**P1**)  
- 6837 unique values  
- Range: **1931 to 2025**  
Nombre de dates NaT : 14426
📅 Pourcentage de dates NaT : 44.82% !!!
- Recommended processing: **binning by key periods**  
![image](https://github.com/user-attachments/assets/ab8feaaa-f81e-4d1f-aaff-e1196cf9326f)

### 3. `Description` → **Capture content relevance with text embeddings** (**P1**)

### 4. `Page Count` → **Reflect reading preferences (short vs. long reads)** (**P1**)  
- 1274 unique values  
- Range: **0 to 15,000 pages**, average: **234 pages**  
- Books with **0 pages**: **3450** (10.72%) → to be excluded  
- Recommended processing: **binning by increments of 50 pages**  
![image](https://github.com/user-attachments/assets/7b4f025a-c6cd-4ed4-bba9-9a69567c7e98)

### 5. `Price` → **Account for affordability and accessibility** (**P2**)  
- Minimum: **0.0 €**  
- Maximum: **442.04 €**  
- Median: **10.99 €**  
- Average: **13.87 €**  
💰 Nombre de livres sans prix : 19493
💰 Pourcentage de livres sans prix : 60.56%
- Books priced at **0 €**: **35** (0.1%)  
![image](https://github.com/user-attachments/assets/a75a50de-5afa-4287-9b37-501ab0c28164)

---

## ❌ Features Excluded from the Current Scope

### 1. `Average Rating`  
- Social quality indicator  
- 97% missing values → not usable in practice  

### 2. `Authors`  
- Potential for reader loyalty insights  
- Lacks supporting metadata (e.g., author nationality) → limited value today  

### 3. Other Features  
- Currently excluded from the model due to low impact or poor data quality

---

## ⚙️ Model 1: Enhanced KNN

A **KNN** model trained on an enriched feature matrix `X` combining structured features and embeddings.

### ➡️ How to Build `X`, the Feature Matrix
Create a DataFrame `X` where:  
- Each column = one feature  
- Textual features = their embedding tensors (flattened)

#### Steps
1. **Prepare the dataset**  
   Start from a cleaned `df` with all raw features.

2. **Process numerical & categorical features**  
   - Use as-is or bin (e.g., `Page Count`, `Price`, `Published Year`)  
   - Normalize if needed

3. **Process textual features**  
   - Generate embeddings (e.g., `Categories`, `Description`)  
   - Flatten embeddings into separate columns (one per dimension)

4. **Assemble `X`**  
   Combine all features into a single DataFrame.  
   Each row = 1 book/item, each column = 1 feature/embedding dimension.

#### Example schema for `X`

| Category_Emb_1 | ... | Description_Emb_1 | ... | Page Count | Published Year | Price |
|----------------|-----|-------------------|-----|------------|----------------|-------|
| 0.134          | ... | 0.872             | ... | 320        | 2015           | 12.99 |

---

### ➕ Features Included in KNN
- `Categories` → embeddings  
- `Published Date` → integers or bins  
- `Description` → embeddings  
- `Page Count` → binned  

---

### 🎛️ Curiosity Gauge  
Define the neighborhood size to balance precision and diversity.  
*No category filtering applied—covered by embeddings.*

| Gauge           | Number of Neighbors      |
|-----------------|--------------------------|
| **Gauge 1**     | Nearest neighbor         |
| **Gauge 2**     | 0.05% (~15th neighbor)   |
| **Gauge 3**     | 1–2% (~320–640 neighbors)|
| **Gauge 4**     | 5% (~1600 neighbors)     |

---

## ⚙️ Model 2: Improved Cosine Similarity

An alternative approach using **cosine similarity** between enriched vectors.

- Leverages the same `X` matrix  
- Can complement or replace KNN  
- To be evaluated based on relevance and performance
