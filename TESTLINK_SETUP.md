# TestLink Integration & Setup Guide

## 1. Overview

This project integrates TestLink with a Python-based Streamlit QA reporting dashboard.

TestLink manages test cases, test plans, builds, and execution results. The reporting application retrieves this information through TestLink's XML-RPC API and transforms it into a format suitable for reporting and metrics.

The integration eliminates the need to manually maintain test execution results in Python files.

## 2. Architecture

The integration follows this data flow:

TestLink
↓
XML-RPC API
↓
testlink_data.py
↓
main.py
↓
app.py
↓
Streamlit Dashboard

### Component responsibilities

| File | Responsibility |
|---|---|
| `app.py` | Streamlit dashboard and presentation |
| `main.py` | Test execution metrics and status calculations |
| `testlink_data.py` | TestLink API communication and data normalization |
| `data/` | Supporting CSV imports and data files |

## 3. Prerequisites

Install the following before setting up the project:

- Python 3.12 or compatible version
- Docker Desktop
- Git
- Visual Studio Code (recommended)
- A running TestLink instance
- A web browser

Install the Python dependencies:

```powershell
python -m pip install streamlit pandas
```

The TestLink integration uses Python's built-in `xmlrpc.client` and does not require an additional XML-RPC package.

## 4. TestLink Installation and Configuration

Set up a local TestLink instance using Docker.

Ensure that:

- TestLink is accessible through your browser.
- The TestLink database is running.
- The XML-RPC API is enabled.

For this project's original local configuration, TestLink was accessible at:

`http://localhost:8090`

### Enable the XML-RPC API

Verify the following setting in TestLink's `config.inc.php`:

```php
$tlCfg->api->enabled = TRUE;
```

The XML-RPC endpoint used by the application is:

`http://localhost:8090/lib/api/xmlrpc/v1/xmlrpc.php`

The endpoint accepts POST requests for XML-RPC operations.

## 5. Configure TestLink

Create or configure the following TestLink resources.

### Test Project

Project name:

`SauceDemo Web Application`

### Test Suite

Suite name:

`01 - Login & Authentication`

### Test Case

Create a test case covering successful login with valid credentials.

Example external ID:

`SD-1`

### Test Plan

Plan name:

`SauceDemo Regression Test Plan`

### Build

Build name:

`SauceDemo Build 1.0`

### Assign Test Cases

Test cases must be assigned to the test plan before they can be retrieved as part of its execution scope.

Navigate to:

Test Plan Management → Add / Remove Test Cases

Select the appropriate test suite and add the required test cases.

### Execute Tests

Navigate to Execute Tests, select the test plan and build, and record the execution result.

## 6. Configure the TestLink API Key

Each TestLink user should generate their own API key through their TestLink account settings.

Do not hardcode API keys in Python files or commit them to source control.

Set the API key as an environment variable in PowerShell:

```powershell
$env:TESTLINK_API_KEY = Read-Host "Enter your TestLink API key"
```

Verify that the variable is configured:

```powershell
if ($env:TESTLINK_API_KEY) {
    "API key is set"
} else {
    "API key is NOT set"
}
```

**Important:** Environment variables configured this way apply only to the current PowerShell session. If a new terminal is opened, configure the variable again.

## 7. Configure the Python Integration

The `testlink_data.py` module communicates with TestLink using the XML-RPC API.

Current configuration values:

- TestLink URL: `http://localhost:8090/lib/api/xmlrpc/v1/xmlrpc.php`
- Test Plan ID: `2`
- Build ID: `1`

These IDs belong to the original local TestLink environment. When setting up another instance, update the values in `testlink_data.py` to match the IDs returned by that instance.

### Test the API connection

From the `qa_test_analyzer` directory, run:

```powershell
python -c "from testlink_data import get_test_results; print(get_test_results())"
```

The application should return a list of test case dictionaries containing their IDs, names, statuses, and other reporting fields.

## 8. Launch the Reporting Dashboard

Navigate to the reporting application directory:

```powershell
cd project-01-SauceDemo/reports/qa_test_analyzer
```

Launch Streamlit:

```powershell
python -m streamlit run app.py
```

Open the dashboard:

`http://localhost:8501`

The dashboard retrieves the latest available execution results from TestLink whenever Streamlit reruns the application.

Refreshing the browser triggers another retrieval.

## 9. Execution Status Mapping

TestLink execution statuses are normalized into dashboard-friendly values.

| TestLink Status | Dashboard Status |
|---|---|
| `p` | PASS |
| `f` | FAIL |
| `b` | BLOCKED |
| `n` | UNKNOWN |

Unknown or unsupported statuses are also normalized to UNKNOWN.

## 10. Current Integration Scope

The current implementation supports:

- Retrieving test cases assigned to a TestLink test plan.
- Retrieving the latest execution result for each test case.
- Filtering execution results by the configured build.
- Converting TestLink status codes into dashboard statuses.
- Calculating pass rates and failure rates.
- Displaying live execution information through Streamlit.

### Current limitations

The following improvements are planned:

- Dynamic test plan and build selection instead of hardcoded IDs.
- Actual TestLink priority and severity mapping.
- Execution history and historical reporting.
- Automated dashboard refresh or scheduled polling.
- Integration with TestLink defect information.
- Export and backup automation.
- More comprehensive API error handling.

Some dashboard fields currently use placeholder values because the adapter does not yet retrieve all test case metadata.

## 11. Troubleshooting

### API key is missing

Error:

`TESTLINK_API_KEY environment variable is not set.`

Solution: Configure the environment variable in the PowerShell session running the application.

### TestLink connection fails

Verify:

- Docker Desktop is running.
- The TestLink application container is running.
- TestLink is accessible through the browser.
- The XML-RPC endpoint is correct.
- The API is enabled.

### No test cases are returned

Verify:

- The correct test project is selected.
- Test cases exist in Test Specifications.
- Test cases have been assigned to the selected test plan.
- The configured test plan ID is correct.

### Execution results are missing

Verify:

- The test case has actually been executed.
- The correct build is selected.
- The configured build ID is correct.
- The test case belongs to the selected test plan.

### Streamlit is displaying old data

Refresh the browser or rerun the Streamlit application.

The current integration retrieves data during application execution rather than continuously polling TestLink.

## 12. Security and Data Protection

- Never commit API keys or credentials.
- Keep local credentials in environment variables.
- Exclude local secrets and environment files from Git.
- Back up the TestLink database and configuration.
- Preserve CSV imports, test case definitions, execution records, and portfolio assets.

A repeatable backup and restore procedure should be established before treating the environment as production-ready.