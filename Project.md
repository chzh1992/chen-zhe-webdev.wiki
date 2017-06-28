# Problem Statement

The website I'm going to build is an online book social network, through which people can share reviews on books, and information on events related to books.

# Solution Description

## Domain Objects
### 1. Book
A book has a title, an author, an ISBN, a publisher, a genre, a page number, a format and a created time.
* #### Relations with other domain objects:
1. A book has zero or more reviews
2. A book is linked to zero or more books (different editions of this book)
### 2. Review
A review has a rating, a text content, a created time and an updated time.
* #### Relations with other domain objects:
1. An review is linked to a book
### 3. Event
* #### Relations with other domain objects:
1. An event is linked to zero or more books

## Human Users
### 1. Reader
#### Goals:
1. Search for books
2. View book details
3. Create/update books
4. Review books
5. Follow an author/publisher
6. 
#### Relations with other users:
1. A reader follows zero or more authors
2. A reader follows zero or more publishers
3. A reader adds zero or more readers as friends
#### Relations with domain objects:
1. A reader has zero or more reviews
2. A reader 
### 2. Author
#### Goals:
1. Create/update books
2. Link books to him/herself
3. 
#### Relations with other users:
1. A seller sends advertisements to a buyer who follows him
2. A seller sends messages to a customer service advisor
#### Relations with domain objects:
1. 
### 3. Publisher
#### Goals:
1. 
#### Relations with other users:
#### Relations with domain objects:



