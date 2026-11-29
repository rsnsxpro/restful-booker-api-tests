# 🔌 Restful-Booker - API Test Automation

Automated API test suite for the [Restful-Booker](https://restful-booker.herokuapp.com/) service using **Postman**, **Newman**, and **GitHub Actions** for Continuous Integration (CI).

## 🎯 Test Coverage (Full CRUD + Auth)
- **Authentication (`POST /auth`):** Generates an auth token and stores it dynamically in environment variables.
- **Create Booking (`POST /booking`):** Validates status code, JSON schema/contract, and captures the created `bookingid`.
- **Get Booking (`GET /booking/:id`):** Verifies data integrity of the created reservation.
- **Update Booking (`PUT /booking/:id`):** Tests authenticated updates using the stored token.
- **Delete Booking (`DELETE /booking/:id`):** Removes the test record and validates cleanup.

## 📂 Repository Structure
- `collections/`: Exported Postman Collection (`.json`) with automated assertions.
- `environments/`: Exported Postman Environment (`.json`) with base URL and dynamic variables.
- `.github/workflows/api-tests.yml`: CI pipeline running Newman automatically on every push.

## 🚀 How to Run Locally
1. Install dependencies:
   ```bash
   npm install