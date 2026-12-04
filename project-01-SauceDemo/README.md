# Project 01 – SauceDemo

## Project Overview

This project covers QA testing of the SauceDemo e-commerce application. Testing includes validating core user workflows, documenting defects, tracking execution results, and building a reporting dashboard to summarize test coverage and outcomes.

The project is organized to represent a structured QA testing environment, with dedicated directories for UI testing, API testing, database validation, test data, documentation, and reporting.

## Project Structure

```text
Project-01-SauceDemo/
│
├── api-tests/
├── database/
├── docs/
├── reports/
│   └── qa_test_analyzer/
│       ├── app.py
│       └── main.py
├── test-data/
│   ├── test_case_data.py
│   └── defect_data.py
└── ui-tests/
```

### Directory Descriptions

- **api-tests/** – API testing scripts and related test resources.
- **database/** – Database validation scripts and queries.
- **docs/** – Test plans, test cases, and project documentation.
- **reports/** – QA reporting tools and test execution summaries.
- **test-data/** – Test case execution data and defect tracking data.
- **ui-tests/** – User interface test scripts and related resources.

## Application Under Test

**Application:** SauceDemo

**Website:** https://www.saucedemo.com/

SauceDemo is an e-commerce demonstration application used to practice testing common online shopping workflows, including authentication, product browsing, cart management, and checkout.

## Testing Objectives

- Validate critical application workflows and functionality.
- Identify, document, and track software defects.
- Evaluate application behavior under different test conditions.
- Verify expected results against actual application behavior.
- Demonstrate structured QA processes and reporting practices.

## Testing Scope

Testing activities will focus on the following areas:

- User authentication and login.
- Product inventory and product details.
- Shopping cart functionality.
- Checkout and order completion.
- Input validation and error handling.
- Application navigation and usability.

## Testing Approach

Testing will follow a structured approach incorporating:

- **Functional Testing:** Verify application features against expected behavior.
- **Regression Testing:** Confirm existing functionality remains intact following changes.
- **Negative Testing:** Evaluate application behavior with invalid or unexpected inputs.
- **Exploratory Testing:** Identify potential defects through unscripted testing.
- **Defect Management:** Document defects, severity, priority, and resolution status.
- **Test Reporting:** Track execution results and summarize overall testing progress.

## Tools & Technologies

- **Python** – Test scripting and reporting logic.
- **Playwright** – Browser automation and UI testing.
- **Streamlit** – QA Test Case Explorer reporting dashboard.
- **Pandas** – Test data organization and reporting.
- **Git / GitHub** – Version control and project management.
- **SQL** – Database querying and validation.
- **Postman** – API testing.
