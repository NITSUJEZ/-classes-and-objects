# Library Management System

A C++ classroom exercise introducing classes, objects and vectors through a small console-based library catalog.

## Features

- Add books with title, author, year and rating.
- Display the current book list.
- Search for a book by exact title.

## Run locally

With a C++17 compiler, from the repository root:

```sh
g++ -std=c++17 LibraryManagementSystem.cpp -o library-catalog
./library-catalog
```

The program stores books in memory for the current session and does not use a database.
