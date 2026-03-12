# Practice Software Testing – API Test Suite

> **QA Automation Assessment | Gideon Adelaja**  
> API Under Test: [https://api.practicesoftwaretesting.com](https://api.practicesoftwaretesting.com)  
> Tool: Postman + Newman (CLI runner)

---

## 📁 Project Structure

```
practicesoftwaretesting-api/
├── PracticeSoftwareTesting_API.postman_collection.json   ← Import into Postman
├── package.json                                          ← Newman runner config
├── reports/                                              ← Auto-generated after run
└── README.md
```

---

## 🧪 What's Tested

| # | Feature          | Total Requests | Positive | Negative |
|---|------------------|---------------|----------|----------|
| 1 | Register User    | 4             | 1        | 3        |
| 2 | Login            | 5             | 1        | 4        |
| 3 | Change Password  | 4             | 1        | 3        |
| 4 | Forgot Password  | 4             | 1        | 3        |
| 5 | Logout           | 3             | 1        | 2        |
|   | **TOTAL**        | **20**        | **5**    | **15**   |

**Total test validations: 55+** (multiple assertions per request)

---

## ✅ Test Validations Per Request

Every request validates:
- **Status code** (correct HTTP code for success and error cases)
- **Response time** (< 3000ms)
- **Content-Type header** (application/json)
- **Response body structure** (required fields present)
- **Security checks** (e.g. password never returned in response, no token leakage)
- **Token format** (JWT validated as 3-part structure)

---

## 🔄 How the Collection Works

The collection is **stateful** — variables flow between requests automatically:

```
Register → saves userEmail, userPassword
    ↓
Login → saves authToken (Bearer JWT)
    ↓
Change Password → uses authToken, updates stored password
    ↓
Forgot Password → uses userEmail
    ↓
Logout → uses authToken, clears it after
```

A **unique email** is generated automatically at runtime using a timestamp, so every run creates a fresh test user and avoids duplicate registration errors.

---

## 🚀 Option A: Run in Postman (Recommended for Submission)

1. Open **Postman**
2. Click **Import** → select `PracticeSoftwareTesting_API.postman_collection.json`
3. Click the collection → **Run collection**
4. Click **Run Practice Software Testing**
5. View results with pass/fail per assertion

---

## 🖥️ Option B: Run via Newman (Command Line)

### Install
```bash
npm install
```

### Run with HTML report
```bash
npm test
```
Report saved to: `reports/api-test-report.html`

### Run CLI only (no report)
```bash
npm run test:cli
```

### Prerequisites
- Node.js v16+
- npm

---

## 📋 Test Cases Summary

### 1. Register New User

| TC ID | Scenario | Expected Status |
|-------|----------|----------------|
| TC-API-R01 | Valid registration with all required fields | 201 Created |
| TC-API-R02 | Duplicate email registration | 400/422 |
| TC-API-R03 | Missing required fields | 422 |
| TC-API-R04 | Invalid email format | 422 |

### 2. Login

| TC ID | Scenario | Expected Status |
|-------|----------|----------------|
| TC-API-L01 | Valid email and password | 200 + JWT token |
| TC-API-L02 | Correct email, wrong password | 401 |
| TC-API-L03 | Non-existent email | 401 |
| TC-API-L04 | Empty credentials | 400/422 |
| TC-API-L05 | Invalid email format | 400/422 |

### 3. Change Password

| TC ID | Scenario | Expected Status |
|-------|----------|----------------|
| TC-API-CP01 | Valid change with auth token | 200 |
| TC-API-CP02 | Wrong current password | 400/422 |
| TC-API-CP03 | No auth token (unauthenticated) | 401 |
| TC-API-CP04 | Mismatched new password confirmation | 422 |

### 4. Forgot Password

| TC ID | Scenario | Expected Status |
|-------|----------|----------------|
| TC-API-FP01 | Valid registered email | 200 |
| TC-API-FP02 | Non-existent email | 200/404 |
| TC-API-FP03 | Invalid email format | 422 |
| TC-API-FP04 | Empty email body | 422 |

### 5. Logout

| TC ID | Scenario | Expected Status |
|-------|----------|----------------|
| TC-API-LO01 | Valid logout with auth token | 200 |
| TC-API-LO02 | Logout without token | 401 |
| TC-API-LO03 | Logout with invalid/expired token | 401 |

---

## ⚠️ Notes

- **Forgot Password** (TC-API-FP02): A security best practice is to return `200` even for unknown emails to prevent user enumeration. Both `200` and `404` are accepted in the test.
- **Change Password flow**: TC-API-CP01 runs after TC-API-L01 — the auth token from login is automatically passed via the `authToken` collection variable.
- The collection uses **pre-request scripts** to generate a unique email on each run, ensuring test isolation.

---

*Prepared by: Gideon Adelaja — QA Engineer / Software Tester*
