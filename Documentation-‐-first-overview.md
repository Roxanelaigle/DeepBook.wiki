# User/Development journey: 


## User Input: 
a) Take a photo of a book
b) or manually add the title of a book


## The title is extracted from the photo
* OCR: Open CV, Yolo, Mistral AI model to convert image to text
* text is returned as a string and may need to be converted (!)


## Find the book based on the string
* the string is compared to Google Books Database
* use CSV database to understand structure
* the 'closest neighbor' is found (input string --> call the Google API with a program that compares all Google entries to find closest neighbor


## Output: Metadata of scanned book (tentative): 
* users see data of the book they scanned (title, author, edition etc., front end shows entry 
* potentially user needs to confirm the book?
* backend stores book details --> ID, title, language, edition etc.


## User Input II:
* User chooses filter (length of pages, themes, language)
* User chooses curiosity 
* take data from user to filter database and then take a close of far neighbour based on curiosity


## Final Output
- User gets book recommendation 
- User gets explanation why book was chosen 




![IMG_4697](https://github.com/user-attachments/assets/072b3289-4519-4c97-9242-b6a950c1bd2e)




# Tech Stack: 

Front Dev
* input 1 to scan or insert title manually
* output 1 to show the book data

* input 2 to insert filter + curiosity
* output 2 to show prosposed book and explanation why chosen


Convert image to text:
* Open CV, Yolo, Mistral AI 


Google Books API:
* call API 


Program to find book in Google books library
* find book based on string
* use CSV database to understand the structure

Program to take book + curiosity + filter to give recommendation
* recommendation + explanation

