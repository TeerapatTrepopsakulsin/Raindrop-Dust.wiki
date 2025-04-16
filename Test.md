# Test Plan
## Objective
To ensure the Raindrop-Dust application functions properly in displaying webpages, presenting AQI data, rendering charts/tables, and handling API input/output reliably.

## In Scope
- Page Accessibility
- AQI Line Chart Interaction
- Table Views
   - Primary Table
   - Secondary Table
   - Hourly Table
- Valid/Invalid API Submission
- Specific API Routes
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
- stress testing

## Testing Types
- Functional Testing
- UI Testing
- API Input Validation
- Negative Testing

## Test Items
- Homepage
- Product Listing Page
- Product Detail Page
- Shopping Cart
- Checkout Process
- User Registration/Login
- Payment Gateway
- Order History

## Tools
- Browser
   - Chrome
   - Firefox
- Selenium
- Postman

## Schedule

# Test Scenarios
| Test ID    | Test Scenario                      | Description     | Preconditions    | Steps | Expected Result |
|------------|----------------------------|------------------------------|--------|------|------|
| 01| Can open the Raindrop-Dust application home page | Ensure the user can access the home page of the application -> Visualisation: Descriptive tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter the Raindrop-Dust URL<br>3. Press Enter | The homepage loads successfully |
| 02 | Can open `/predictive` | Ensure the user can access `/predictive` -> Visualisation: Predictive tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/predictive`<br>3. Press Enter | The Visualisation: Predictive tab loads successfully |
| 03 | Can open `/dataset` | Ensure the user can access `/dataset` -> Data: Dataset tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/dataset`<br>3. Press Enter | The Data: Dataset tab loads successfully |
| 04 | Can open `/api` | Ensure the user can access `/api` -> API: API tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api`<br>3. Press Enter | The API: API tab loads successfully |
| 05 | Can open `/api_docs` | Ensure the user can access `/api_docs` -> API: Documents tab | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api_docs`<br>3. Press Enter | The API: Documents app loads successfully |
| 06 | View and interact with the AQI Line Chart | Check the visibility and dynamic interactions of the AQI line chart | The home page is opened | 1. Observe the chart<br>2. Adjust the chart size<br>3. Observe the chart update | AQI chart is visible and responds correctly to the change |
| 07 | View the primary table | Verify the primary table is correctly shown | The `/dataset` is opened | 1. Click on the primary table<br>2. Observe data in the table | The primary table appears with correct data |
| 08 | View the secondary table | Verify the secondary table is correctly shown | The `/dataset` is opened | 1. Click on the secondary table<br>2. Observe data in the table | The secondary table appears with correct data |
| 09 | View the hourly table | Verify the hourly table is correctly shown | The `/dataset` is opened | 1. Click on the hourly table<br>2. Observe data in the table | The hourly table appears with correct data |
| 10 | Submit a valid API path and get the response data | Test the user's ability to input a valid API path and receive data | The `/api` is opened | 1. Enter `/data/latest?limit=1` (a valid API path) in the input<br>2. Press Enter | The data is returned and displayed properly |
| 11 | Submit invalid API path and get no data response | Ensure the system blocks invalid API paths | The `/api` is opened | 1. Enter `/data/late?` (an invalid API path) in the input<br>2. Press Enter | Error message is shown and no data response returned |
| 12 | Submit `/data/latest` with a _limit_ and receive the correct number of the most recent data with correct data | Verify that when enter `/data/latest` with a _limit_ parameter, the `/data/latest` endpoint is called with said parameter, and the API returns the correct number of the most recent data with correct data. | The `/api` is opened | 1. Enter `/data/latest?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 5 of the most recent data, sorted from the most recent data with correct data |
| 13 | Submit `/data` with _start_date, end_date, skip, and limit_ and receive the correct data | Verify that when enter `/data` with _start_date, end_date, skip, and limit_ parameters, the `/data` endpoint is called with said parameters, and the API returns the correct data | The `/api` is opened | 1. Enter `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2`in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 2 data between 2025-04-01 to 2025-04-03 with no skip, sorted from the most recent data with correct data |
| 14 | Submit `/forecast/1day` with a _limit_ and receive the correct data | Verify that when enter `/forecast/1day` with a _limit_ parameter, the `/forecast/1day` endpoint is called with said parameter, and the API returns the correct data | The `/api` is opened | 1. Enter `/forecast/1day?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 5 forecast, sorted by chronological order with correct data |
| 15 | Submit `/raw/secondary` with _limit and sort_ and receive the correct data | Verify that when enter `raw/secondary` with _limit and sort_ parameter, the `raw/secondary` endpoint is called with said parameters, and the API returns the correct data | The `/api` is opened | 1. Enter `/raw/secondary?limit=3&sort=1` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned containing exactly 3 raw, sorted from the most recent raw with correct data |

# Test Cases
| Test ID    | Test Case Description   | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
|------------|-------------------------|---------------|------------|-----------|-----------------|---------------|--------|
| 01 | Can open the Raindrop-Dust application home page | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter the Raindrop-Dust URL<br>3. Press Enter | URL | The homepage loads successfully | ??? | P/N |
| 02 | Can open `/predictive` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/predictive`<br>3. Press Enter | URL/predictive | The Visualisation: Predictive tab loads successfully | ??? | P/N |
| 03 | Can open `/dataset` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/dataset`<br>3. Press Enter | URL/dataset | The Data: Dataset tab loads successfully | ??? | P/N |
| 04 | Can open `/api` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api`<br>3. Press Enter | URL/api | The API: API tab loads successfully | ??? | P/N |
| 05 | Can open `/api_docs` | - Internet connection<br>- Application running<br>- The database is accessible | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api_docs`<br>3. Press Enter | URL/api_docs | The API: Documents app loads successfully | ??? | P/N |
| 06 | View and interact with the AQI Line Chart | The home page is opened | 1. Observe the chart<br>2. Adjust the chart size<br>3. Observe the chart update | - | AQI chart is visible and responds correctly to the change | ??? | P/N |
| 07 | View the primary table | The `/dataset` is opened | 1. Click on the primary table<br>2. Observe data in the table | - | The primary table appears with correct data | ??? | P/N |
| 08 | View the secondary table | The `/dataset` is opened | 1. Click on the secondary table<br>2. Observe data in the table | - | The secondary table appears with correct data | ??? | P/N |
| 09 | View the hourly table | The `/dataset` is opened | 1. Click on the hourly table<br>2. Observe data in the table | - | The hourly table appears with correct data | ??? | P/N |
| 10 | Submit a valid API path and get the response data | The `/api` is opened | 1. Enter `/data/latest?limit=1` (a valid API path) in the input<br>2. Press Enter | API path: `/data/latest?limit=1` | The data is returned and displayed properly | ??? | P/N |
| 11 | Submit invalid API path and get no data response | The `/api` is opened | 1. Enter `/data/late?` (an invalid API path) in the input<br>2. Press Enter | API path: `/data/late?` | Error message is shown and no data response returned | ??? | P/N |
| 12 | Submit `/data/latest` with a _limit_ and receive the correct number of the most recent data with correct data | The `/api` is opened | 1. Enter `/data/latest?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | API path: `/data/latest?limit=5` | The data is returned containing exactly 5 of the most recent data, sorted from the most recent data with correct data | ??? | P/N |
| 13 | Submit `/data` with _start_date, end_date, skip, and limit_ and receive the correct data | The `/api` is opened | 1. Enter `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2`in the input<br>2. Press Enter<br>3. Observe the data response | API path: `/data?start_date=2025-04-01&end_date=2025-04-03&skip=0&limit=2` | The data is returned containing exactly 2 data between 2025-04-01 to 2025-04-03 with no skip, sorted from the most recent data with correct data | ??? | P/N |
| 14 | Submit `/forecast/1day` with a _limit_ and receive the correct data | The `/api` is opened | 1. Enter `/forecast/1day?limit=5` in the input<br>2. Press Enter<br>3. Observe the data response | API path: `/forecast/1day?limit=5` | The data is returned containing exactly 5 forecast, sorted by chronological order with correct data | ??? | P/N |
| 15 | Submit `/raw/secondary` with _limit and sort_ and receive the correct data | The `/api` is opened | 1. Enter `/raw/secondary?limit=3&sort=1` in the input<br>2. Press Enter<br>3. Observe the data response | API path: `/raw/secondary?limit=3&sort=1` | The data is returned containing exactly 3 raw, sorted from the most recent raw with correct data | ??? | P/N |

# Defect Report
| ID | Summary | Description | Steps to Reproduce | Expected Result | Actual Result | Severity | Priority | Status | Attachments |
|----|---------|-------------|--------------------|-----------------|---------------|----------|----------|--------|-------------|
| 01 | Unsupposed Invalid API Path Error for default `/data/summary` | `/data/summary` with default parameters causes an unsupposed invalid API Path error | 1. Enter `/data/summary` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned with correct data | The unsupposed invalid API Path error occurs | Moderate | Medium | In Progress | ![image](https://github.com/user-attachments/assets/ba127bac-8b3e-4d58-b2a0-e86863192ad3) |
| 02 | Unsupposed Invalid API Path Error for `/data/summary` with _start_date == end_date_ | `/data/summary` with _start_date == end_date_ causes an unsupposed invalid API Path error | 1. Enter `/data/summary/custom?start_date=2025-03-25&end_date=2025-03-25` in the input<br>2. Press Enter<br>3. Observe the data response | The data is returned with [] | The unsupposed invalid API Path error occurs | Moderate | Medium | In Progress | ![image](https://github.com/user-attachments/assets/2b6ffb51-76a0-458c-b733-c9c8703f9a53) |