# Practice Software Testing – API Test Suite

> **QA Automation Assessment | Gideon Adelaja**  
> API Under Test: [https://api.practicesoftwaretesting.com](https://api.practicesoftwaretesting.com)  
> Tool: Postman + Newman (CLI runner)

Link to the Postman coolection https://gideon-adelaja-7353230.postman.co/workspace/GideonQA's-Workspace~d220ac7d-99c4-4659-82c9-7723e97323c3/collection/52652096-329bb86e-03a8-4225-8026-392070eb64a6?action=share&source=copy-link&creator=52652096

##  Project Structure

---

## What's Tested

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

## Test Validations Per Request

Every request validates:
- **Status code** (correct HTTP code for success and error cases)
- **Response time** (< 3000ms)
- **Content-Type header** (application/json)
- **Response body structure** (required fields present)
- **Security checks** (e.g. password never returned in response, no token leakage)
- **Token format** (JWT validated as 3-part structure)

---

## How the Collection Works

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



## Test Cases Summary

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

## Notes

- **Forgot Password** (TC-API-FP02): A security best practice is to return `200` even for unknown emails to prevent user enumeration. Both `200` and `404` are accepted in the test.
- **Change Password flow**: TC-API-CP01 runs after TC-API-L01 — the auth token from login is automatically passed via the `authToken` collection variable.
- The collection uses **pre-request scripts** to generate a unique email on each run, ensuring test isolation.


Prepared by: Gideon Adelaja — QA Engineer 
