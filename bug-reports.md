# Bug Reports — Swag Labs (saucedemo.com)

Exploratory testing of https://www.saucedemo.com under the `problem_user` account, compared against `standard_user`. Bugs were tracked in Jira (project SWAG, Scrum board).

**Environment (all bugs):** MacBook Air M3 (2024), macOS 27.2.1, Brave 1.100.58

| ID | Summary | Severity | Priority |
| --- | --- | --- | --- |
| SWAG-1 | Clicking "Sauce Labs Fleece Jacket" opens "ITEM NOT FOUND" page with price "$√-1" | Critical | High |
| SWAG-2 | All product images on Products page show the same placeholder image | Major | High |
| SWAG-3 | Cart icon shows 1 item, but "Your Cart" page is empty | Critical | High |

---

## SWAG-1 — Clicking "Sauce Labs Fleece Jacket" opens "ITEM NOT FOUND" page with price "$√-1" (problem_user)

**Preconditions:** User is not logged in

**Steps to reproduce**
1. Open https://www.saucedemo.com
2. Enter "problem_user" in the "Username" field
3. Enter "secret_sauce" in the "Password" field
4. Click "Login"
5. Click "Sauce Labs Fleece Jacket" on the Products page

**Expected result:** Product page of "Sauce Labs Fleece Jacket" opens with price "$49.99"

**Actual result:** "ITEM NOT FOUND" page opens: product name is "ITEM NOT FOUND", price is "$√-1", description is unrelated placeholder text

**Severity:** Critical · **Priority:** High

![Item not found page](screenshots/swag-1_item_not_found.png)

---

## SWAG-2 — All product images on Products page show the same placeholder image (problem_user)

**Preconditions:** User is not logged in

**Steps to reproduce**
1. Open https://www.saucedemo.com
2. Enter "problem_user" in the "Username" field
3. Enter "secret_sauce" in the "Password" field
4. Click "Login"

**Expected result:** Each product shows its own image (e.g., a backpack for "Sauce Labs Backpack")

**Actual result:** All 6 products show the same placeholder image (a dog). Network: every product loads `sl-404-Cq1a9k9X.jpg` instead of its own image

**Note:** Not reproducible with "standard_user" — the page loads product-specific images (`sauce-backpack-1200x1500.jpg`, etc.)

**Severity:** Major · **Priority:** High

![Products page](screenshots/swag-2_products_problem_user.png)
![Network comparison](screenshots/swag-2_network.png)

---

## SWAG-3 — Cart icon shows 1 item, but "Your Cart" page is empty after adding "Sauce Labs Fleece Jacket" (problem_user)

**Preconditions:** User is not logged in; cart is empty

**Steps to reproduce**
1. Open https://www.saucedemo.com
2. Enter "problem_user" in the "Username" field
3. Enter "secret_sauce" in the "Password" field
4. Click "Login"
5. Click "Sauce Labs Fleece Jacket" on the Products page
6. Click "Add to cart"
7. Click the cart icon in the top right corner

**Expected result:** "Your Cart" page shows "Sauce Labs Fleece Jacket", quantity 1, price $49.99

**Actual result**
1. Cart icon badge shows "1"
2. "Your Cart" page shows no products: the list under "QTY / Description" is empty

**Note:** Products added from the Products list are displayed correctly

**Severity:** Critical · **Priority:** High

![Empty cart](screenshots/swag-3_empty_cart.png)
