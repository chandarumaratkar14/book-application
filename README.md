# book-application
REST API for adding, finding, updating and deleting books, built with Spring Boot, Spring Data JPA and MySQL.

Book Application

A REST API to add, find, update and delete books, built with Spring Boot and MySQL.

Tech Stack
Java 17
Spring Boot (Web MVC, Data JPA)
MySQL
Lombok
Maven
Project Structure
src/main/java/com/example/BookApplication
├── Controller   # REST endpoints
├── Service      # Business logic
├── Repository   # Database access
└── Entity       # Book model
Setup
Clone the repository and open the project folder.
Create the database:
sql
CREATE DATABASE Book_Application;
Set your MySQL password in the DB_PASSWORD environment variable. application.properties should contain:
properties
spring.datasource.password=${DB_PASSWORD}

Change spring.datasource.username if you don't use root.

Run the application:
bash
mvn spring-boot:run

The API starts at http://localhost:8080. Hibernate creates or updates the table on startup.

API Endpoints
Method	Endpoint	Description
POST	/book/v1/addBook	Add a book
GET	/book/v1/getBook/{bookName}	Find a book by its exact title
PUT	/book/v1/updateBook/{id}	Update a book
DELETE	/book/v1/deleteBook/{id}	Delete a book
Sample request body (POST and PUT)
json
{
  "title": "Wings of Fire",
  "author": "A. P. J. Abdul Kalam",
  "genre": "Autobiography"
}
