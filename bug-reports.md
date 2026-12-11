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

---

# Bug Reports — McDonald's iOS app (real-world mobile testing)

**Environment (both bugs):** iPhone 16 Pro, iOS 27.2.1, McDonald's app 3.55.1

| ID | Summary | Severity | Priority |
| --- | --- | --- | --- |
| BG-004 | Email and Password fields are cleared on Sign in page after temporary loss of internet connection | Minor | Medium |
| BG-005 | App blocks all features on launch when Location permission is denied | Major | Medium |

## BG-004 — Email and Password fields are cleared on Sign in page after temporary loss of internet connection

**Preconditions:** User is not logged in; user has a registered account; Location permission is allowed

**Steps to reproduce**
1. Open McDonald's app
2. Tap "Більше" in the bottom menu bar
3. Tap "Мій профіль"
4. Tap "Увійти"
5. Tap "Увійти" on the registration page
6. Enter a valid email and password
7. Turn on Airplane mode
8. Tap "Увійти"
9. Turn off Airplane mode
10. Tap "Спробувати ще раз"

**Expected result:** After tapping "Спробувати ще раз", the Email and Password fields still contain the entered values

**Actual result:** The Email and Password fields are empty; the user has to enter the data again

**Severity:** Minor · **Priority:** Medium

[Video](screenshots/bg-004_login_fields_cleared.mp4)

## BG-005 — App blocks all features on launch when Location permission is denied; no option to choose city manually

**Preconditions:** Location permission is set to "Never"

**Steps to reproduce**
1. Open McDonald's app

**Expected result:** The app explains why location is needed and offers to continue without it: the user can select a city and restaurant manually

**Actual result:** The app shows only a screen asking to enable location with a single "Увімкнути" button. There is no option to skip it or choose a city manually; the rest of the app is not accessible

**Note:** May be intended behavior; reported as a usability issue: users who deny location cannot use the app at all

**Severity:** Major · **Priority:** Medium

[Video](screenshots/bg-005_location_required.mp4)

---

# Accessibility — Swag Labs (saucedemo.com)

## BG-006 — No visible focus indicator on Login button when navigating with keyboard (Tab)

**Environment:** MacBook Air M3 (2024), macOS 27.2.1, Brave 1.100.58

**Preconditions:** User is not logged in

**Steps to reproduce**
1. Open https://www.saucedemo.com
2. Press Tab 4 times (focus moves: link → Username → Password → Login button)
3. Press Enter

**Expected result:** The Login button shows a visible focus indicator (e.g., an outline) — WCAG 2.4.7 Focus Visible

**Actual result:** The Login button looks the same as without focus. Pressing Enter submits the form, which confirms the focus is on the button.

**Note:** Reproducible in Brave and Safari. Lighthouse Accessibility score for this page is 100 — the issue was found by manual keyboard testing.

**Severity:** Minor · **Priority:** Low

![No focus on Login button](screenshots/bg-006_no_focus_login.png)
