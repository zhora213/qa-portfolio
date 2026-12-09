# Test Cases — Registration Form

Test design techniques: boundary value analysis (Age field, valid range 18–99) and equivalence partitioning (Email field).

## TC-002 — Registration with age above maximum (100) is rejected

| Field | Value |
| --- | --- |
| Preconditions | User is not logged in; registration page is available |
| Test data | Age = 100; other fields: valid data |

**Steps**
1. Open the registration page
2. Fill all required fields with valid data
3. Enter "100" in the "Age" field
4. Click "Register"

**Expected result**
1. Error message "Age is above the maximum" is displayed under the "Age" field
2. User stays on the registration page
3. Account is not created

## TC-003 — Registration with valid email is successful

| Field | Value |
| --- | --- |
| Preconditions | User is not logged in; registration page is available |
| Test data | Email = testemail@gmail.com; other fields: valid data |

**Steps**
1. Open the registration page
2. Fill all required fields with valid data
3. Enter "testemail@gmail.com" in the "Email" field
4. Click "Register"

**Expected result**
1. Success message "Account created" is displayed
2. User is redirected to the main page
3. Account is created

## TC-004 — Registration with email without "@" is rejected

| Field | Value |
| --- | --- |
| Preconditions | User is not logged in; registration page is available |
| Test data | Email = testemailgmail.com; other fields: valid data |

**Steps**
1. Open the registration page
2. Fill all required fields with valid data
3. Enter "testemailgmail.com" in the "Email" field
4. Click "Register"

**Expected result**
1. Error message "Please enter a valid email address" is displayed under the "Email" field
2. User stays on the registration page
3. Account is not created

## TC-005 — Registration with email without "." in the domain is rejected

| Field | Value |
| --- | --- |
| Preconditions | User is not logged in; registration page is available |
| Test data | Email = testemail@gmailcom; other fields: valid data |

**Steps**
1. Open the registration page
2. Fill all required fields with valid data
3. Enter "testemail@gmailcom" in the "Email" field
4. Click "Register"

**Expected result**
1. Error message "Please enter a valid email address" is displayed under the "Email" field
2. User stays on the registration page
3. Account is not created

> Note: browsers' built-in `type="email"` validation treats `user@host` without a dot as valid. Whether this case is a defect depends on the requirements.
