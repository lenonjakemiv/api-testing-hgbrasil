# 💰 Financial API Testing - HG Brasil

![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/GIT-E44C30?style=for-the-badge&logo=git&logoColor=white)

Integration, contract, and regression testing project for a financial API using Postman and JavaScript.

---

## 📌 Project Overview
This project focuses on validating the reliability and integrity of financial data provided by the **HG Brasil Finance API**.

The main goal is to ensure that currency exchange rates and stock market data follow expected structures, data types, and business rules, reducing the risk of inconsistent or invalid data in real-world financial systems.

---

## 🧪 Test Strategy
This project covers multiple testing approaches:

*   **Functional Testing** → Validates API responses and business rules.
*   **Contract Testing** → Ensures response structure using JSON Schema validation (AJV).
*   **Integration Testing** → Validates consistency between API layers (currencies and stocks data).
*   **Regression Testing** → Ensures existing behavior remains stable after changes.

---

## 🛠️ Technologies Used
*   **Postman** (API Client & Test Runner)
*   **JavaScript** (Postman Scripts)
*   **AJV** (Another JSON Schema Validator)
*   **JSON Schema Validation**

---

## ✅ Test Coverage

### 🔹 1. HTTP Status Validation
*   Ensures the API responds with **HTTP 200 OK**.

### 🔹 2. Response Structure Validation
*   Confirms the presence of key objects: `results`, `currencies` and `stocks`.

### 🔹 3. JSON Body Validation
*   Verifies that the response contains a valid JSON body.

### 🔹 4. Environment Validation
*   Ensures tests are executed against the correct environment (e.g., production).

### 🔹 5. Business Rule Validation
*   Validates that currency values exist, are numeric, and follow logical constraints (e.g., values greater than zero).

### 🔹 6. Dynamic Currency Validation (Schema-Based)
All currency objects (USD, EUR, GBP, etc.) are validated dynamically using JSON Schema:
*   **Required fields:** `name`, `buy`.
*   **Optional fields:** `sell` (number or null), `variation`.
*   ✔️ Automatically adapts to new currencies without test changes.

### 🔹 7. Dynamic Stock Market Validation (Schema-Based)
All stock market entries are validated dynamically:
*   **Required fields:** `name`, `location`, `points`, `variation`.
*   ✔️ Ensures consistency across all stock data entries.

---

## 🔄 Dynamic Testing Approach
Instead of hardcoding validations for each currency or stock, this project uses dynamic iteration:
*   Iterates through all available objects.
*   Applies schema validation automatically.
*   Reduces maintenance effort and improves scalability.

---

## 🚀 How to Run the Tests

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/lenonjakemiv/api-testing-hgbrasil.git](https://github.com/lenonjakemiv/api-testing-hgbrasil.git)
    Import the Postman collection: Import the .json files for the collection and environment.

2. Set up environment variables: Configure your HG Brasil API Key in the environment variables.

3. Run: Execute the requests or use the Collection Runner.
