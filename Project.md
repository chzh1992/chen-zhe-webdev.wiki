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

* #### Relations with other domain objects:
1. An review is linked to a book
### 3. Event
* #### Relations with other domain objects:
1. An event is linked to zero or more books

## Human Users
### 1. Reader
#### Goals:
1. Search for products
2. View product details
3. Add products to an order
4. Place an order
5. Cancel an order
6. View orders
7. Review a product
8. Follow a seller
9. Communicate with a customer service advisor
#### Relations with other users:
1. A buyer follows a seller
2. A buyer sends messages to a sale associate
#### Relations with domain objects:
1. A buyer creates many orders
2. A buyer writes/updates many reviews
3. 
### 2. Author
#### Goals:
1. CRUD products
2. Fulfill an order
3. Cancel an order
4. Communicate with a customer service advisor
5. Send advertisements to followers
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



