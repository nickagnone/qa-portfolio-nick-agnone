# Project 01 – SauceDemo QA Testing & Reporting

## 1. Project Overview

This project demonstrates a structured Quality Assurance (QA) testing environment built around the SauceDemo e-commerce application.

The project covers functional testing, test case management, defect tracking, execution reporting, and the development of a Python-based QA reporting dashboard.

TestLink is used to organize test plans, test suites, test cases, and execution results. A custom Streamlit application integrates with TestLink through its XML-RPC API to retrieve execution data and calculate QA metrics.

The overall objective is to demonstrate practical QA processes, test management, API integration, and reporting capabilities within a single portfolio project.

## 2. Project Structure

```text
project-01-SauceDemo/
│
├── api-tests/
│
├── database/
│
├── docs/
│
│
├── reports/
│   └── qa_test_analyzer/
│       ├── app.py
│       ├── main.py
│       ├── testlink_data.py
│       └── data/
│           └── TEST_CASE_IMPORT_12032026.csv
│
├── test-data/
│   ├── test_case_data.py
│   └── defect_data.py
│
└── ui-tests/
```

### Directory Descriptions

| Directory / File | Description |
|---|---|
| `api-tests/` | API testing scripts and supporting resources. |
| `database/` | Database validation scripts and SQL queries. |
| `docs/` | Project documentation and setup instructions. |
| `reports/` | QA reporting applications and execution summaries. |
| `reports/qa_test_analyzer/` | Streamlit-based QA reporting application. |
| `test-data/` | Supporting test case and defect data. |
| `ui-tests/` | User interface testing scripts and resources. |
| `app.py` | Streamlit dashboard and presentation layer. |
| `main.py` | Test status grouping and QA metrics calculations. |
| `testlink_data.py` | TestLink XML-RPC API integration and data transformation. |

## 3. Application Under Test

**Application:** SauceDemo

**Website:** https://www.saucedemo.com/

SauceDemo is an e-commerce demonstration application used to practice testing common online shopping workflows.

Primary application functionality includes authentication, product browsing, shopping cart management, and checkout.

## 4. Testing Objectives

- Validate critical application workflows and functionality.
- Identify, document, and track software defects.
- Verify expected results against actual application behavior.
- Evaluate application behavior under positive and negative test conditions.
- Maintain structured test documentation and execution records.
- Demonstrate QA reporting, test management, and quality improvement practices.

## 5. Testing Scope

Testing activities focus on the following application areas:

- User authentication and login.
- Product inventory and product details.
- Shopping cart functionality.
- Checkout and order completion.
- Input validation and error handling.
- Application navigation and usability.

## 6. Testing Approach

Testing follows a structured approach incorporating:

- **Functional Testing:** Verify application functionality against documented requirements and expected behavior.
- **Regression Testing:** Confirm existing functionality continues to operate following changes.
- **Negative Testing:** Evaluate application behavior with invalid or unexpected inputs.
- **Exploratory Testing:** Identify potential defects through unscripted testing.
- **Defect Management:** Document defects, severity, priority, and resolution status.
- **Test Management:** Organize test plans, suites, test cases, and execution activities using TestLink.
- **Test Reporting:** Track execution results and summarize testing progress through the reporting dashboard.

## 7. Test Management – TestLink

Test planning and test case management are handled using TestLink, deployed locally through Docker Compose.

### Current TestLink Configuration

| Component | Configuration |
|---|---|
| Test Project | SauceDemo Web Application |
| Test Plan | SauceDemo Regression Test Plan |
| Test Suite | 01 - Login & Authentication |
| Initial Test Case | SD-1 – Verify successful login with valid credentials |
| Build | SauceDemo Build 1.0 |
| Execution Result | PASS |

TestLink is used to:

- Organize test projects and test suites.
- Document test cases, execution steps, and expected results.
- Assign test cases to test plans.
- Manage builds and execution activities.
- Record and review test execution results.

### Portfolio Viewer Access

A dedicated `portfolio_viewer` Guest account has been configured for read-only project review.

- **Username:** `portfolio_viewer`
- **Role:** Guest (read-only)
- **Password:** Provided separately for demonstration access.

Administrator credentials and passwords are not stored in this repository.

**Access limitation:** TestLink currently runs locally and is not publicly accessible. Secure remote hosting may be considered as a future enhancement.

## 8. TestLink API Integration & QA Reporting

The project includes a custom Python reporting application built with Streamlit.

The application integrates with TestLink through its XML-RPC API, retrieving test cases assigned to the configured test plan and their latest execution results for the selected build.

This replaces manually maintained execution results as the primary source for the dashboard's test execution metrics.

### Integration Architecture

```text
TestLink
   |
   v
XML-RPC API
   |
   v
testlink_data.py
   |
   v
main.py
   |
   v
app.py
   |
   v
Streamlit QA Dashboard
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| TestLink | Test management and execution tracking. |
| XML-RPC API | Provides access to TestLink project and execution data. |
| `testlink_data.py` | Retrieves and normalizes TestLink data. |
| `main.py` | Groups test statuses and calculates QA metrics. |
| `app.py` | Displays test execution summaries and reporting tables. |
| Streamlit | Provides the interactive reporting interface. |

### Current Integration Features

- Retrieve test cases assigned to a TestLink test plan.
- Retrieve the latest execution result for each assigned test case.
- Filter execution results using the configured build.
- Normalize TestLink execution statuses.
- Calculate passed, failed, skipped, and unknown test counts.
- Calculate pass and failure rates.
- Display live TestLink execution data through Streamlit.

### Execution Status Mapping

| TestLink Status | Dashboard Status |
|---|---|
| `p` | PASS |
| `f` | FAIL |
| `b` | BLOCKED |
| `n` | UNKNOWN |

Unsupported or unrecognized statuses are also categorized as UNKNOWN.

### Dashboard Behavior

The dashboard retrieves TestLink data whenever the Streamlit application reruns.

Refreshing the browser or rerunning the application triggers another API request, allowing updated test cases and execution results to appear without manually updating Python test data.

The application does not currently poll TestLink continuously in the background.

**Current implementation note:** Test plan and build IDs are configured directly in the integration module. Priority and severity fields currently use placeholder values, and defect reporting still uses supporting local test data.

## 9. Accessing the Local Environment

TestLink is deployed locally using Docker Compose.

### Local Environment

| Component | Configuration |
|---|---|
| Application URL | http://localhost:8090 |
| Deployment | Docker Compose |
| Database | MySQL 8.4 |
| Application Runtime | PHP 8.3 |
| Reporting Application | Streamlit |
| TestLink API | XML-RPC |

### Starting TestLink

1. Install and start Docker Desktop.
2. Navigate to the local TestLink deployment directory.
3. Start the Docker Compose environment:

```powershell
docker compose up -d
```

4. Open TestLink:

`http://localhost:8090`

5. Log in using a configured TestLink account.

### Starting the Reporting Dashboard

Navigate to the reporting application directory:

```powershell
cd project-01-SauceDemo/reports/qa_test_analyzer
```

Install the Python dependencies if necessary:

```powershell
python -m pip install streamlit pandas
```

Configure the TestLink API key in PowerShell:

```powershell
$env:TESTLINK_API_KEY = Read-Host "Enter your TestLink API key"
```

Start the dashboard:

```powershell
python -m streamlit run app.py
```

Open the dashboard:

`http://localhost:8501`

**Important:** The API key must be configured in the same PowerShell session used to launch Streamlit. Never commit API credentials to Git.

For complete installation, configuration, and troubleshooting instructions, see [TESTLINK_SETUP.md](../../TESTLINK_SETUP.md).

## 10. Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Test scripting, API integration, and reporting logic. |
| Playwright | Browser automation and UI testing. |
| Streamlit | Interactive QA reporting dashboard. |
| Pandas | Test data organization and reporting. |
| TestLink | Test planning, case management, and execution tracking. |
| XML-RPC | TestLink API communication. |
| Docker | Local containerized TestLink deployment. |
| MySQL | TestLink database management. |
| PHP 8.3 | TestLink application runtime. |
| SQL | Database querying and validation. |
| Postman | API testing. |
| Git / GitHub | Version control and project management. |

## 11. Future Development Roadmap

Planned enhancements include:

- **Dynamic Configuration:** Replace hardcoded TestLink test plan and build IDs with configurable selections.
- **Test Case Metadata:** Retrieve actual priority, severity, and other test case attributes from TestLink.
- **Execution History:** Track historical execution results and display trends over time.
- **Defect Integration:** Retrieve and report defect information through TestLink or its associated issue tracking system.
- **Automated Refresh:** Introduce scheduled polling or configurable dashboard refresh intervals.
- **Data Protection:** Establish repeatable database backups, data exports, and restoration procedures.
- **Remote Access:** Explore secure hosting options for external portfolio reviewers.

## 12. Project Status

The initial TestLink integration is operational.

The project has successfully demonstrated:

- Local TestLink deployment using Docker Compose.
- Test project, plan, suite, and test case configuration.
- Test execution and result recording.
- XML-RPC API authentication and data retrieval.
- Python-based API data transformation.
- Separation of data retrieval from metrics calculations.
- Live execution reporting through Streamlit.

Development will continue as additional test cases, execution scenarios, reporting capabilities, and automation are introduced.