# Day 1

## Questions:

* curiosity: how to we implement the curiosity level bar when recommending books? 
  * Potential suggestion: When curiosity is 5, we suggest neighbor 5-7

* in order to avoid having the same book but another edition being recommended (as KNN would be the closest here, we could do the following:
  * if first word of the title is the same then move to the next closest neighbor
  * or otherwise do not recommend the same author 


## Decisions 

* curiosity: we are using 3 levels for now
  * level 1: same genre, closest neighbor using CamemBERT for the description (instead of word2vector) 
  * level 2: any genre, closest neighbor using CamemBERT for the description (instead of word2vector) 
  * level 3: different genre, KNN of 5%
  * --> important: potentially add an if function if the first word of the title is the same to avoid choosing the same book which is just a different version (see question in the second bullet point above)

# Day 2 


## KNN 
-> enriching beyond the description: add features in the encoding:
- Genre
- Book size
- Publication period

-> 4 levels of curiosity gauge:
1/ Same genre, closest neighbor, different author
2/ Relax genre restriction, closest neighbor, different author
3/ Force another genre, closest neighbor
4/ Force another genre, neighbor with 5% distance

## Database:

Check for duplicates on the title / with different ISBNs

## OCR Process:
i) On a single book:
Step 1: OpenCV & Tesseract
Step 2: Test Easy YOLO OCR
ii) On multiple books:
Use YOLO to identify the books
Then call the OCR model

## Frontend:

step 1 : Photo upload upstream: preprocessing  
step 2 : confirmation of the books  
step 3 : call the API   
step 4 : Final render: display the image associated with the recommendation by calling the URL provided by Google Books   

## End of day notes

### 0. API
MVP (35k unique lines)  
To do:  
- to package  
Nice to have:  
- gather more data  

### 1A. OCR
MVP OK (EasyOCR)  
To do:  
- package  
Nice to have:  
- refine the parameters to get more accurate text readings  
- train the model to decipher what’s title vs. author vs. edition?  

### 3. Recherche CSV
[[For Wednesday]]  

### 4. Recommendation / KNN
MVP OK  

### 5. Front
MVP OK  
Nice to have:  
- separate from our main, and link through an API  

# Day 3 
- API call package (Google) -> @Adrien Aixala  
- Finalization front -> @Niklas Friese & @Roxane LAIGLE  
    - [@Niklas Friese] : "confirm" block (ISB10) + recommandation + image format changing url  
    - [@Roxane LAIGLE] : photo import / API call  
- Finalization of the KNN package -> [@Frédéric Saudemont] Test cosine similarity  
- Block 1B: TF-IDF: fetch a text from the CSV database & return the nearest neighbor -> Roxane / Adrien / Niklas   
- P2: Business thinking on the recommendation logic: On what criteria should we recommend a book? -> 
[@Roxane LAIGLE]

# Day 4

# Project Tasks & Roadmap

## 📚 Recommendation Algorithm - @frederic

1. **Run initial tests**  
   - Test the algorithm on a sample of 20 books.

2. **Refine the recommendation algorithm**  
   - Use **embeddings** on:
     - Title  
     - Description  
     - Categories  
   - Apply filters:
     - Number of pages  
     - Other filters (once the database is enriched)

3. **Compare algorithms**  
   - Cosine Similarity  
   - KNN  

4. **Expand recommendations**  
   - Display 3 recommendations instead of just 1.


## 🖥️ Frontend & API - @roxane

- Add sliders on the frontend for:
  - **Curiosity level** → *"I’m more or less curious"*  
  - **Reading frequency** → *"I’m more or less a heavy reader"*  
  - Additional filters (once the database is enriched)

- Run the API locally.


## 🗂️ Enrich the Database - @niklas (backup: @adrien)

- Add new features:
  - Literary movements  
  - Customer reviews & ratings  

- Data sources to explore:
  - [Open Library API](https://openlibrary.org/developers/api)  
  - [Goodreads](https://www.goodreads.com/api)  
  - Kaggle datasets (e.g., Amazon reviews)

## 🏷️ YOLO & OCR - @adrien

