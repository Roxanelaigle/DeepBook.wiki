## ✅ 1. Database Enrichment (**Priority 1**)

👥 **Owner**: @Niklas

### 🔹 `data.gouv` CSV, that includes:
isbn, title, last_updated, offers_count, min_price, min_price_compensation, currency, url, editeur, format, nb_page, classification_decitre_1, classification_decitre_2, classification_decitre_3, souscategorie, souscategorie2
➡️ **Priority 2**: Consider integrating `classification_decitre_1/2/3` to enrich thematic classification in our CSV database.

---

### 🔹 Open Library : The database includes **French books**, although predominantly English.
1. **Investigate** calling the Open Library API to retrieve the **publication date** and enrich our CSV ➡️ **Priority 1**
2. **Evaluate** using Open Library as a **global database** for English books  
   ⚠️ **Challenge**: manage database size.

---

## 🟦 2. User Input / Data Capture (**Priority 2**)

👥 **Owner**: @all

### 🔹 Goal
Add functionality to **take a picture of the book spine** to extract the ISBN using **barcode detection**.

### 🔹 Approach
- Model example: **YOLO** or alternative **object detection** algorithms.
- Dataset available on **Roboflow**.
- Workflow:  
  `Detection ➡️ Expand window ➡️ Capture ISBN`

---

## ✅ 3. Text Preprocessing Before Embeddings (**Priority 1**)

👥 **Owner**: @all

### 🔹 Tasks to Test
- Process on **POS-tagged text** (`word_TAG`)
- **Remove stopwords**
- Apply **lemmatization**
- Remove **named entities** using **NER**

### 🔹 Recommended Tools
- **SpaCy** (efficient for French)
- **NLTK** (alternative)

---

## 🚀 4. Perspectives & Next Steps (For Demo Day)

### 🔹 Long-Term Improvements
- Integrate **Reinforcement Learning**
- Develop an **evaluation methodology** for the recommendation model  
  ➡️ How to measure **relevance and quality** of recommendations?