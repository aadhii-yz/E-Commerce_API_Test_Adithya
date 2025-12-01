# E-Commerce_API_Test_Adithya

Title: “Automated API Test Suite for E-Commerce Backend”

Objective:

Build a complete Postman collection that tests key endpoints (user login, product listing, cart operations, order placement).

Expected Output:

API test collection with assertions and test script


# Usage


```bash
# Clone repo
git clone https://github.com/aadhii-yz/E-Commerce_API_Test_Adithya
cd E-Commerce_API_Test_Adithya

# Install dependencies
npm i -g newman newman-reporter-htmlextra

# Run ProductListing
newman run ./Adithya-S_24BCT003_ProductListing.postman_collection.json -d ./productListDataCSV.csv

# Run CartOperations
newman run ./Adithya-S_24BCT003_CartOperations-2025-12-01-04-32-06-873-0.html

# Run UserLogin
newman run ./Adithya-S_24BCT003_UserLogin-2025-12-01-04-33-27-744-0.html
```
