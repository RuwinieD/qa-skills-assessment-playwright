# QA Skills Assessment - Playwright Automation

## Overview
This project contains Playwright automation scripts for testing the related best seller products feature on an eBay wallet product page.

## Tech Stack
- Playwright
- JavaScript
- Node.js
- VS Code
- GitHub

## Framework Structure
- tests
- pages
- fixtures
- utils

## Test Coverage
- Verify related products section is displayed
- Verify related products count is not more than 6
- Verify related products are clickable

## Setup Instructions

1. Install **Node.js**
2. Clone the repository
3. Install dependencies
4. Install Playwright browsers

## Run Tests

Run all tests:
npx playwright test

## Run Tests
```bash
npx playwright test
npx playwright test --headed


## View Test Report
npx playwright show-report


## Notes

Since the automation runs against the **live eBay website**, the DOM structure or selectors may change depending on region, product data, or UI updates. The framework is structured to allow easy updates to selectors if needed.

## Author

Ruwinie Dissanayake
