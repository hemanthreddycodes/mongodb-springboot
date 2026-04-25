# Spring Boot MongoDB CRUD API

A REST API built with Spring Boot and MongoDB for book management.

## Features
- Create a book
- Read books by genre
- Update a book
- Delete a book

## Technologies Used
- Java
- Spring Boot
- MongoDB
- Maven

## How to Run
1. Make sure MongoDB is running
2. Run the Spring Boot application
3. Use Postman to test the API

## API Endpoints
- POST /createBook - Create a new book
- GET /genre/{genre} - Get books by genre
- PUT /updateBook/{id} - Update a book
- DELETE /deleteBook/{id} - Delete a book