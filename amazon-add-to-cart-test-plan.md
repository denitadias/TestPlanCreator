# Test Plan: Amazon "Add to Cart" Feature

## 1. Project Overview
- **Project Name:** Amazon E-commerce Platform
- **Feature Name:** Add to Cart Flow
- **Author:** Antigravity (Test Plan Creator Skill)
- **Date:** 2026-01-30

## 2. Test Objectives
Ensure that users can successfully add single or multiple items (with or without variations) to their shopping cart from different entry points, and that the cart state (count and subtotal) updates correctly across the platform.

## 3. Scope
- **In Scope:**
  - Adding items from the Product Detail Page (PDP).
  - Adding items from Search Results (if available).
  - Multi-item additions (quantity selector).
  - Variation selection (size/color) requirement before adding.
  - Cart sidebar/confirmation overlay visibility.
  - Persistence of cart state after navigation.
- **Out of Scope:**
  - "Buy Now" flow (direct checkout).
  - Removing items from the cart (covered in Cart Management test plan).
  - Payment processing or shipping selection.

## 4. Test Strategy
- **Unit Testing:** Validate utility functions for calculating subtotals and item counts.
- **Integration Testing:** Verify API calls to the cart service on "Add to Cart" click.
- **E2E Testing:** Playwright/Selenium scripts to simulate user flow from search to cart confirmation.

## 5. Test Environment
- **Browser:** Chrome, Firefox, Safari (Mobile/Desktop)
- **OS:** Windows, macOS, iOS, Android
- **URL:** https://www.amazon.com

## 6. Test Cases

| ID | Category | Description | Pre-conditions | Steps | Expected Result | Priority |
|---|---|---|---|---|---|---|
| TC-01 | Functional | Happy Path: Add single item from PDP | User is on a product page with an item in stock. | 1. Click "Add to Cart". | Success message/sidebar appears. Cart icon count increments to 1. | High |
| TC-02 | Functional | Add item with quantity > 1 | User is on a product page. | 1. Select "2" from Quantity dropdown.<br>2. Click "Add to Cart". | Cart icon count increments by 2. Sidebar shows correct subtotal for 2 items. | High |
| TC-03 | Negative | Add item without selecting variation | User is on a product with variations (e.g., shirt sizes). | 1. Click "Add to Cart" without selecting a size. | Validation error appears (prompting to select size). Item is NOT added. | High |
| TC-04 | Functional | Add item from Search Results | User is on the Search Results page. | 1. Locate product with "Add to Cart" button.<br>2. Click button. | Item added successfully without navigating away from search results. | Medium |
| TC-05 | UI/UX | Verify Cart Sidebar UI | User adds an item. | 1. Click "Add to Cart". | Sidebar displays item image, price, "Proceed to Checkout", and "Go to Cart" buttons. | Medium |
| TC-06 | Edge Case | Add out-of-stock item | User navigates to a product that is currently unavailable. | 1. Attempt to find "Add to Cart" button. | Button should be hidden or disabled. "Email me when available" might be present. | High |
| TC-07 | Functional | Persistence after Refresh | User adds an item to cart. | 1. Add item.<br>2. Refresh page. | Cart icon count remains consistent after page reload. | High |

## 7. Defect Reporting
All bugs should be logged in Jira with:
- **Severity/Priority**
- **Reproducible Steps**
- **Screenshots/Video recordings**
- **Browser/Device info**

## 8. Approval Criteria
- 100% of High priority test cases pass.
- Cart count is 100% accurate across all pages.
- No UI regressions in the cart sidebar overlay.
