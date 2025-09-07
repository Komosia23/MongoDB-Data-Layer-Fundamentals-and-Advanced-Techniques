# PLP Bookstore MongoDB Assignment

## Overview
This project demonstrates fundamental and advanced MongoDB techniques using a bookstore database. The tasks include:

- Setting up a MongoDB database and collection
- Inserting sample book documents
- Performing CRUD operations
- Executing advanced queries (filtering, projection, sorting, pagination)
- Using aggregation pipelines
- Implementing indexing for performance optimization

## Database Setup
1. **Install MongoDB**  
   - Local: [MongoDB Community Edition](https://www.mongodb.com/try/download/community)  
   - Cloud: [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

2. **Database & Collection**
   - Database: `plp_bookstore`
   - Collection: `books`

## Files
- `plp_bookstore_submission.js` – contains:
  - Data insertion (10 diverse books)
  - Basic CRUD queries
  - Advanced queries
  - Aggregation pipelines
  - Indexing and performance checks

- `screenshot.png` – screenshot of the database and collection in MongoDB Compass/Atlas

## Running the Script
1. Open **MongoDB Shell (mongosh)** or connect to your Atlas cluster.
2. Run the script:
```bash
load("plp_bookstore_submission.js")
