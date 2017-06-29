# Problem Statement

The website I'm going to build is an online book social network, through which people can share reviews on books, and information on events related to books.

# Solution Description

## Domain Objects
### 1. Book
A book has a title, an author, an ISBN, a publisher, a genre, a page number, a format ,a created time and reviews.
* #### Relations with other domain objects:
1. A book has zero or more reviews
### 2. Review
A review has a reviewer, a rating, a text content, a created time ,an updated time and a corresponding book.
* #### Relations with other domain objects:
1. An review is linked to a book
### 3. Event
An event has a poster, a text content and a created time and corresponding books.
* #### Relations with other domain objects:
1. An event is linked to zero or more books
## Human Users
### 1. Reader
A reader has a username, a password, a photo, an introduction, a reading list, following users and followers. 
#### Goals:
Search for books
View book details
Create/update books
Review books
Follow an author/publisher
View posts from authors/publishers that s/he is following
add/remove books to/from his/her reading list
#### Relations with other users:
1. A reader follows authors
2. A reader follows publishers
3. A reader follows readers
#### Relations with domain objects:
1. A reader has zero or more reviews
2. A reader has zero or more books in his/her reading list
### 2. Author
An author has a username, a password, a photo, an introduction, a reading list, following users, followers, books and posted events.
#### Goals:
Search for books
View book details
Create/update books
Review books
Link books to him/herself
Post events
#### Relations with other users:
Be followed by readers
Follow readers/publishers
#### Relations with domain objects:
1. An author has one or more books
2. An author has zero or more reviews
3. An author has zero or more events
### 3. Publisher
A publisher has a username, a password, a photo, an introduction, following users, followers, books, posted events and location.
#### Goals:
Search for books
View book details
Create/update books
Link books to it
Post events
#### Relations with other users:
Be followed by readers
Be followed by authors
#### Relations with domain objects:
1. A publisher has one or more books
3. A publisher has zero or more events

# API I'm interested in: Goodreads


