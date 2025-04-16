# Test Plan
## Objective
To ensure the Raindrop-Dust application functions properly in presenting AQI data, rendering charts/tables, managing file downloads, and handling API input/output reliably.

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
| 01| Can open the Rain-drop application home page | Ensure the user can access the home page of the application -> Visualisation: Descriptive tab | - Internet connection<br>- Application running | 1. Open a web browser<br>2. Enter the Rain-drop URL<br>3. Press Enter | The homepage loads successfully |
| 02 | Can open `/predictive` | Ensure the user can access `/predictive` -> Visualisation: Predictive tab | - Internet connection<br>- Application running | 1. Open a web browser<br>2. Enter `the Rain-drop URL/predictive`<br>3. Press Enter | The Visualisation: Predictive tab loads successfully |
| 03 | Can open `/dataset` | Ensure the user can access `/dataset` -> Data: Dataset tab | - Internet connection<br>- Application running | 1. Open a web browser<br>2. Enter `the Rain-drop URL/dataset`<br>3. Press Enter | The Data: Dataset tab loads successfully |
| 04 | Can open `/api` | Ensure the user can access `/api` -> API: API tab | - Internet connection<br>- Application running | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api`<br>3. Press Enter | The API: API tab loads successfully |
| 05 | Can open `/api_docs` | Ensure the user can access `/api_docs` -> API: Documents tab | - Internet connection<br>- Application running | 1. Open a web browser<br>2. Enter `the Rain-drop URL/api_docs`<br>3. Press Enter | The API: Documents app loads successfully |
| 06 | View and interact with the AQI Line Chart | Check chart visibility and dynamic interactions of the AQI line chart


# Test Cases
| Test ID    | Test Case Description   | Preconditions           | Steps | Expected Result |

# Defect Report

# Test Summary Report 