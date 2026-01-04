# IBM-internship-day-3
1. app.js

This is the main server file of the application.

Uses Express.js to create a REST API.

Handles CRUD operations for books:

Create: Add minimum 7 predefined books to the database.

Read:

Fetch all books

Fetch books by category

Fetch books published after 2015

Update:

Increase or decrease available copies

Change the category of a book

Delete:

Delete a book only if availableCopies is 0

Listens on port 3000 and starts the server.

Acts as the controller layer, connecting requests to database logic.

2. bookmodel.js

This file defines the Book data model using Mongoose.

Creates a schema for books with fields:

title

author

category

publishedYear

availableCopies (cannot be negative)

Converts the schema into a Mongoose model named Book.

This model is used in app.js to interact with MongoDB.



3. db.js

This file manages the MongoDB database connection.

Uses Mongoose to connect to MongoDB.

Connects to the database named libraryDB.

Prints a success message if connected, or an error message if not.

Exports the mongoose connection so it can be reused in other files.

 Acts as the database configuration file.

4. package.json

This file contains project dependency information.

Lists the required packages:

express → for server and routing

mongoose → for MongoDB interaction

Helps install dependencies using npm install.

 Acts as the project metadata and dependency manager.

5. package-lock.json

This file locks the exact versions of all installed dependencies.

Automatically generated when npm install is run.

Ensures the project behaves the same across different systems.

Contains detailed dependency tree information.

 Used for dependency consistency and stability. 
 
