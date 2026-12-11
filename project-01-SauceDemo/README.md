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
- **Test Management:** Organize test plans, suites, test cases, and execution activities using TestLink.
- **Test Reporting:** Track execution results and summarize overall testing progress.

## Test Management

Test planning and test case management are handled using TestLink, deployed locally through Docker.

The TestLink environment is configured to support structured test documentation and execution management.

Current test management setup includes:

- **Test Project:** SauceDemo Web Application
- **Test Plan:** SauceDemo Regression Test Plan
- **Test Suite:** 01 - Login & Authentication
- **Test Cases:** Initial functional login test case documented with execution steps and expected results.
- **User Access:** Separate Guest account configured for read-only project access.

TestLink is used to organize test cases, document execution steps, define expected results, and manage test execution.

Future enhancements will include integrating TestLink data with the QA reporting dashboard to automatically reflect test case development and execution results.

## Accessing TestLink

TestLink is deployed locally using Docker Compose.

### Local Environment

- **Application URL:** http://localhost:8090
- **Deployment:** Docker Compose
- **Database:** MySQL 8.4
- **Application Runtime:** PHP 8.3

### Getting Started

1. Clone or download the project repository.
2. Ensure Docker Desktop is installed and running.
3. Navigate to the local TestLink deployment directory.
4. Start the environment using Docker Compose:

   ```bash
   docker compose up -d
   ```

5. Open http://localhost:8090 in your browser.
6. Log in using a configured TestLink account.

### Portfolio Viewer Credentials

A dedicated Guest account is configured for reviewing the SauceDemo TestLink project.

- **Username:** `portfolio_viewer`
- **Password:** Provided separately for demonstration access.
- **Role:** Guest (read-only)
- **Permissions:** View test projects, test suites, test cases, and documented test steps.

The Guest account does not have administrative permissions or the ability to delete project data.

For security, passwords and administrator credentials are not stored in this repository.

**Access limitation:** TestLink is currently hosted locally and is not publicly accessible. Remote portfolio access may be configured as a future enhancement.

## Tools & Technologies

- **Python** – Test scripting and reporting logic.
- **Playwright** – Browser automation and UI testing.
- **Streamlit** – QA Test Case Explorer reporting dashboard.
- **Pandas** – Test data organization and reporting.
- **TestLink** – Test planning, test case management, and execution tracking.
- **Docker** – Local containerized TestLink deployment.
- **MySQL** – TestLink database management.
- **PHP 8.3** – TestLink application runtime.
- **Git / GitHub** – Version control and project management.
- **SQL** – Database querying and validation.
- **Postman** – API testing.

## Test Management & Reporting Roadmap

Planned enhancements to the project include:

- Integrate the Streamlit reporting dashboard with TestLink data.
- Automatically retrieve test cases and execution results from TestLink.
- Reduce reliance on manually maintained test data.
- Generate updated QA metrics and execution summaries.
- Establish repeatable TestLink database backups and data exports.
- Preserve test plans, suites, cases, execution history, and supporting configuration.
- Explore secure remote hosting to allow external portfolio reviewers to access the TestLink environment.