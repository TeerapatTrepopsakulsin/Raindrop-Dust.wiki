# Test Plan

## Objective
To ensure the Raindrop Dust application functions properly in displaying webpages, presenting AQI data, rendering charts/tables, and handling API input/output reliably.

## In Scope
- Page Accessibility
- AQI Line Chart Interaction
- Table Views
   - Primary Table
   - Secondary Table
   - Hourly Table
- Valid/Invalid API Submission
- API Endpoints
   - data
      - /data/latest
      - /data
      - /data/pm
      - /data/aqi
      - /data/particle
      - /data/summary
      - /data/summary/custom
   - forecast
      - /forecast/1day
      - /forecast/3day
   - raw
      - /raw/primary
      - /raw/secondary
      - /raw/hourly

## Out Of Scope
- Backend performance
- Security Testing
- Stress Testing
- Load Testing

## Testing Techniques
- Functional Testing
- UI Testing
- Input Validation Testing
- Negative Testing
- Boundary Testing
- Exploratory Testing

## Test Environment
- OS: Windows 11
- Browser: Microsoft Edge
- URL: `http://localhost:8501`
- Tools: Python 3.11, unittest, Selenium WebDriver, WebDriverManager

## Test Schedule
| Phase                       | Start Date  | End Date    | Duration |
|-----------------------------|-------------|-------------|----------|
| Test Plan Review            | 14-04-2025  | 14-04-2025  | 1 day    |
| Test Case Design            | 15-04-2025  | 15-04-2025  | 1 day    |
| Test Case Execution         | 16-04-2025  | 17-04-2025  | 2 days   |
| Defect Logging and Re-testing | 17-04-2025  | 17-04-2025  | 1 day  |

## Test Scenarios
| Test ID    | Test Scenario                      | Description     | Preconditions    | Test Steps | Expected Result |
|------------|----------------------------|------------------------------|--------|------|------|
| 01| Can open the Raindrop-Dust application home page | Ensure the user can access the home page of the application -> Visualisation: Current tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/`<br>3. Press Enter | The Visualisation: Current tab loads successfully |
| 02 | Can open `/descriptive` | Ensure the user can access `/descriptive` -> Visualisation: Descriptive tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/descriptive`<br>3. Press Enter | The Visualisation: Descriptive tab loads successfully |
| 03 | Can open `/dataset` | Ensure the user can access `/dataset` -> Data: Dataset tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/dataset`<br>3. Press Enter | The Data: Dataset tab loads successfully |
| 04 | Can open `/api` | Ensure the user can access `/api` -> API: API tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/api`<br>3. Press Enter | The API: API tab loads successfully |
| 05 | View and interact with the AQI Line Chart | Check the visibility and dynamic interactions of the AQI line chart | The `/descriptive` is opened | 1. Observe the chart<br>2. Adjust the chart size<br>3. Observe the chart update | AQI chart is visible and responds correctly to the change |
| 06 | View the primary table | Verify the primary table is correctly shown | The `/dataset` is opened | 1. Click on the primary table<br>2. Observe data in the table | The primary table appears with correct data |
| 07 | View the secondary table | Verify the secondary table is correctly shown | The `/dataset` is opened | 1. Click on the secondary table<br>2. Observe data in the table | The secondary table appears with correct data |
| 08 | View the hourly table | Verify the hourly table is correctly shown | The `/dataset` is opened | 1. Click on the hourly table<br>2. Observe data in the table | The hourly table appears with correct data |
| 09 | Submit a valid API endpoint and get the response data | Test the user's ability to input a valid API endpoint and receive data | The `/api` is opened | 1. Enter `/data/latest?limit=2` (a valid API endpoint) in the input<br>2. Press Enter | The data is returned and displayed properly |
| 10 | Submit invalid API endpoint and get no data response | Ensure the system blocks invalid API endpoint | The `/api` is opened | 1. Enter `/data/late?` (an invalid API endpoint) in the input<br>2. Press Enter | The Invalid API endpoint text shows up with no data response returned |
| 11 | Submit `/data/latest` with a _limit_ and receive the correct number of the most recent data with correct data | Verify that when enter `/data/latest` with a _limit_ parameter, the `/data/latest` endpoint is called with said parameter, and the API returns the correct number of the most recent data with correct data. | The `/api` is opened | 1. Enter `/data/latest?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 5 of the most recent data, sorted from the most recent data with correct data |
| 12 | Submit `/data` with _start_date, end_date, skip, and limit_ and receive the correct data | Verify that when enter `/data` with _start_date, end_date, skip, and limit_ parameters, the `/data` endpoint is called with said parameters, and the API returns the correct data | The `/api` is opened | 1. Enter `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2`in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 2 data between 2025-04-01 to 2025-04-03 with no skip, sorted from the most recent data with correct data |
| 13 | Submit `/forecast/1day` with a _limit_ and receive the correct data | Verify that when enter `/forecast/1day` with a _limit_ parameter, the `/forecast/1day` endpoint is called with said parameter, and the API returns the correct data | The `/api` is opened | 1. Enter `/forecast/1day?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 5 forecast, sorted by chronological order with correct data |
| 14 | Submit `/raw/secondary` with _limit and sort_ and receive the correct data | Verify that when enter `raw/secondary` with _limit and sort_ parameter, the `raw/secondary` endpoint is called with said parameters, and the API returns the correct data | The `/api` is opened | 1. Enter `/raw/secondary?limit=3&sort=1` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 3 raw, sorted from the most recent raw with correct data |
| 15 | Submit API endpoint with a boundary limit and get an empty list | Ensure the system can handle API endpoint with a boundary limit by returning an empty list | The `/api` is opened | 1. Enter `/data/summary/custom?start_date=2025-03-25&end_date=2025-03-25` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned with an empty list |

## Test Cases
| Test ID    | Test Case Description   | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
|------------|-------------------------|---------------|------------|-----------|-----------------|---------------|--------|
| 01 | Can open the Raindrop-Dust application home page | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501`<br>3. Press Enter | URL: `http://localhost:8501` | The Visualisation: Current tab loads successfully | The Visualisation: Current tab loads successfully | Pass |
| 02 | Can open `/descriptive` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/descriptive`<br>3. Press Enter | URL: `http://localhost:8501/descriptive` | The Visualisation: Descriptive tab loads successfully | The Visualisation: Descriptive tab loads successfully | Pass |
| 03 | Can open `/dataset` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/dataset`<br>3. Press Enter | URL: `http://localhost:8501/dataset` | The Data: Dataset tab loads successfully | The Data: Dataset tab loads successfully | Pass |
| 04 | Can open `/api` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `http://localhost:8501/api`<br>3. Press Enter | URL: `http://localhost:8501/api` | The API: API tab loads successfully | The API: API tab loads successfully | Pass |
| 05 | View and interact with the AQI Line Chart | The `/descriptive` is opened | 1. Observe the chart<br>2. Adjust the chart size<br>3. Observe the chart update | - | AQI chart is visible and responds correctly to the change | AQI chart is visible and responds correctly to the change | Pass |
| 06 | View the primary table | The `/dataset` is opened | 1. Click on the primary table<br>2. Observe data in the table | - | The primary table appears with correct data | The primary table appears with correct data | Pass |
| 07 | View the secondary table | The `/dataset` is opened | 1. Click on the secondary table<br>2. Observe data in the table | - | The secondary table appears with correct data | The secondary table appears with correct data | Pass |
| 08 | View the hourly table | The `/dataset` is opened | 1. Click on the hourly table<br>2. Observe data in the table | - | The hourly table appears with correct data | The hourly table appears with correct data | Pass |
| 09 | Submit a valid API endpoint and get the response data | The `/api` is opened | 1. Enter `/data/latest?limit=2` (a valid API endpoint) in the input<br>2. Press Enter | API endpoint: `/data/latest?limit=2` | The data is returned and displayed properly | The data is returned and displayed properly | Pass |
| 10 | Submit invalid API endpoint and get no data response | The `/api` is opened | 1. Enter `/data/late?` (an invalid API endpoint) in the input<br>2. Press Enter | API endpoint: `/data/late?` | The Invalid API endpoint text shows up with no data response returned | The Invalid API endpoint text shows up with no data response returned | Pass |
| 11 | Submit `/data/latest` with a _limit_ and receive the correct number of the most recent data with correct data | The `/api` is opened | 1. Enter `/data/latest?limit=2` in the input<br>2. Press Enter<br>3. Observe the data response | API endpoint: `/data/latest?limit=5` | The data is returned containing exactly 5 of the most recent data, sorted from the most recent data with correct data | The data is returned containing exactly 5 of the most recent data, sorted from the most recent data with correct data | Pass |
| 12 | Submit `/data` with _start_date, end_date, skip, and limit_ and receive the correct data | The `/api` is opened | 1. Enter `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2`in the input<br>2. Press Enter<br>3. Observe the data response | API endpoint: `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2` | The data is returned containing exactly 2 data between 2025-04-01 to 2025-04-03 with no skip, sorted from the most recent data with correct data | The data is returned containing exactly 2 data between 2025-04-01 to 2025-04-03 with no skip, sorted from the most recent data with correct data | Pass |
| 13 | Submit `/forecast/1day` with a _limit_ and receive the correct data | The `/api` is opened | 1. Enter `/forecast/1day?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | API endpoint: `/forecast/1day?limit=5` | The data is returned containing exactly 5 forecast, sorted by chronological order with correct data | The data is returned containing exactly 5 forecast, sorted by chronological order with correct data | Pass |
| 14 | Submit `/raw/secondary` with _limit and sort_ and receive the correct data | The `/api` is opened | 1. Enter `/raw/secondary?limit=3&sort=1` in the input<br>2. Press Enter<br>3. Observe the data response | API endpoint: `/raw/secondary?limit=3&sort=1` | The data is returned containing exactly 3 raw, sorted from the most recent raw with correct data | The data is returned containing exactly 3 raw, sorted from the most recent raw with correct data | Pass |
| 15 | Submit API endpoint with a boundary limit and get an empty list | The `/api` is opened | 1. Enter `/data/summary/custom?start_date=2025-03-25&end_date=2025-03-25` in the input<br>2. Press Enter<br>3. Observe the data response | API endpoint: `/data/summary/custom?start_date=2025-03-25&end_date=2025-03-25` | The data is returned with an empty list | The Invalid API endpoint text shows up with no data response returned | Fail |

## Defect Report
| ID | Summary | Description | Steps to Reproduce | Expected Result | Actual Result | Severity | Priority | Status | Attachments |
|----|---------|-------------|--------------------|-----------------|---------------|----------|----------|--------|-------------|
| 01 | Unsupposed Invalid API endpoint for default `/data/summary` | `/data/summary` with default parameters causes an unsupposed invalid API endpoint | 1. Enter `/data/summary` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned with correct data | The unsupposed invalid API endpoint occurs | Moderate | Medium | Resolved | ![image](https://github.com/user-attachments/assets/ba127bac-8b3e-4d58-b2a0-e86863192ad3) |
| 02 | Unsupposed Invalid API endpoint for `/data/summary/custom` with _start_date == end_date_ | `/data/summary/custom` with _start_date == end_date_ causes an unsupposed invalid API endpoint | 1. Enter `/data/summary/custom?start_date=2025-03-25&end_date=2025-03-25` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned with [] | The unsupposed invalid API endpoint occurs | Moderate | Medium | In Progress | ![image](https://github.com/user-attachments/assets/2b6ffb51-76a0-458c-b733-c9c8703f9a53) |

***

# Test Report

Project Name: Raindrop Dust

Tested By: Pattharamon D.

Test Duration: 14 - 17 April 2025

## Environment
- Windows 11
- Microsoft Edge
- Localhost Server

## Test Summary
- Total Test Cases: 15
- Passed: 14
- Failed: 1
- Pass Rate: 93.33 %

## Highlights
- Main pages loaded successfully (/, /descriptive, /dataset, /api).
- AQI Line Chart and all tables (primary, secondary, hourly) functioned correctly.
- Valid API inputs returned expected results with accurate filtering and sorting.
- Invalid API inputs were mostly handled correctly with proper validation messages, except for an edge case on `/data/summary/custom`.

## Issues Found (Defects)
| ID | Summary | Severity | Status |
|----|---------|----------|--------|
| 01 | Unsupposed Invalid API endpoint for default `/data/summary` | Moderate | Resolved |
| 02 | Unsupposed Invalid API endpoint for `/data/summary/custom` with _start_date == end_date_ | Moderate | In Progress |

## Conclusion
The Raindrop-Dust application is stable and functionally complete, being usable for typical user flows. The minor issue of the edge case logic in `/data/summary/custom` has been identified and is being addressed.

## Links
- Automatic Test: [Raindrop Dust Automatic Test](https://github.com/TeerapatTrepopsakulsin/Raindrop-Dust-Automatic-Test)
- Presentation: [Raindrop Dust Presentation](https://drive.google.com/file/d/1Xq88w0tLlcWIWMrA83p7SuaM0h9cMhVA/view?usp=sharing)
- Documentation: [Raindrop Dust Documentation](https://drive.google.com/file/d/1UCa80GuNc1PKIxTXWzpCmMnGhTQSII1C/view?usp=drive_link)