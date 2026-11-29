# 🇵🇰 Smart Life Planner
### Pakistan Trip Planner & Monthly Budget Manager

<p align="center">
  <strong>Plan Smarter • Travel Better • Manage Your Money</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/OOP-Implemented-success" alt="OOP">
  <img src="https://img.shields.io/badge/Storage-JSON-orange" alt="JSON">
  <img src="https://img.shields.io/badge/Reports-PDF-red?logo=adobeacrobatreader" alt="PDF">
  <img src="https://img.shields.io/badge/Testing-pytest-blueviolet?logo=pytest" alt="pytest">
  <img src="https://img.shields.io/badge/Website-GitHub%20Pages-brightgreen?logo=github" alt="GitHub Pages">
</p>

<p align="center">
  **[🌐 LIVE WEBSITE PREVIEW]([https://meesam-ali-sherazi.github.io/python-smart-life-planner/](https://tangerine-arithmetic-c83649.netlify.app/)**  
  **[💻 GITHUB REPOSITORY](https://github.com/meesam-ali-sherazi/python-smart-life-planner)**
</p>

---

## 📌 Project Overview

**Smart Life Planner** is a Python-based application that combines two useful systems in one project:

1. **Pakistan Trip Planner** – helps users estimate travel costs, check budget feasibility, find affordable alternatives and generate day-wise itineraries.
2. **Monthly Budget Manager** – helps users manage monthly income, planned expenses, actual spending, savings and overspending.

The project demonstrates practical Python programming, Object-Oriented Programming (OOP), JSON data storage, input validation, exception handling, automated testing and PDF report generation.

## 🌐 Live Website Preview

<p align="center">
  <a href="https://meesam-ali-sherazi.github.io/python-smart-life-planner/">
    <img src="https://img.shields.io/badge/OPEN-LIVE%20WEBSITE-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Live Website">
  </a>
</p>

The website preview includes:

- Interactive dashboard
- Pakistan destination exploration
- Trip planning interface
- Itinerary preview
- Monthly budget management preview
- Savings goals
- Trip comparison
- Reports section
- Packing checklist
- Dark mode

**Website technology:** HTML, CSS and JavaScript.

> **Note:** GitHub Pages hosts the static website preview. The Python command-line application runs locally. JSON records and generated PDF reports are managed by the Python application separately. The live link becomes accessible after GitHub Pages deployment is enabled.

---

## ✨ Main Features

| Feature | Description |
|---|---|
| Pakistan Trip Planner | Plan trips to popular destinations |
| Cost Calculator | Calculate travel and accommodation expenses |
| Budget Checker | Check whether a trip is affordable |
| Trip Optimizer | Suggest affordable alternatives |
| Itinerary Generator | Generate day-wise travel plans |
| Trip Manager | Review, modify, confirm and cancel trip changes |
| Monthly Budget Manager | Manage monthly income and expenses |
| Expense Tracking | Record actual expenses with descriptions and dates |
| Savings Analysis | Calculate remaining balance and savings |
| Overspending Detection | Identify budget overspending |
| JSON Persistence | Save and load application records |
| PDF Reports | Generate trip and monthly budget reports |
| Website Preview | Explore the interactive website |

---

## 🏔️ Module 1: Pakistan Trip Planner

The Trip Planner calculates estimated trip costs according to the user's budget, destination, number of travellers, trip duration and preferences.

### Supported Destinations

| Destination | Region | Type |
|---|---|---|
| Murree | Punjab | Mountain |
| Nathiagali | Khyber Pakhtunkhwa | Mountain |
| Swat | Khyber Pakhtunkhwa | Mountain |
| Kalam | Khyber Pakhtunkhwa | Mountain |
| Hunza | Gilgit-Baltistan | Mountain |
| Skardu | Gilgit-Baltistan | Mountain |
| Naran | Khyber Pakhtunkhwa | Mountain |
| Lahore | Punjab | City |
| Islamabad | Federal Capital | City |

### User Inputs

- Total budget in PKR
- Number of travellers
- Departure city
- Destination preference
- Number of days and nights
- Trip category: Budget, Standard or Premium
- Transport preference: Economy, Standard or Premium
- Accommodation preference: Budget, Standard or Luxury
- Destination type

### Smart Planning

- Calculates transportation, accommodation, food and activities.
- Includes an emergency allowance.
- Calculates the required number of rooms.
- Checks whether the trip is within budget.
- Suggests affordable alternatives.
- Generates a day-wise itinerary.
- Supports trip review, modification and confirmation.

---

## 💰 Module 2: Monthly Budget Manager

The Budget Manager helps users organize monthly finances.

### Main Capabilities

- Create a monthly budget.
- Select Home & Kitchen or Personal Finance.
- Set monthly income.
- Add planned expense categories.
- Record actual expenses.
- Update and delete planned categories.
- Update and delete actual expenses.
- Track expense descriptions and dates.
- Calculate total planned and actual spending.
- Calculate remaining balance and savings.
- Identify overspending.
- Generate monthly budget PDF reports.

---

## 🧮 Trip Cost Calculation

### Cost Components

| Component | Calculation |
|---|---|
| Transportation | Transport cost per person × travellers |
| Accommodation | Rooms required × room cost × nights |
| Food | Food cost per person per day × travellers × days |
| Activities | Activities and miscellaneous cost × travellers |
| Emergency Allowance | Calculated emergency provision |
| Total Cost | Sum of all cost components |

### Room Calculation

The application calculates the required rooms using the room capacity of the destination.

```python
rooms = math.ceil(travellers / room_capacity)
```

### Budget Feasibility

```python
remaining_budget = available_budget - total_trip_cost
```

- Positive amount = Budget remaining
- Zero = Exact budget
- Negative amount = Budget shortage

### Preference Options

| Preference | Options |
|---|---|
| Trip Category | Budget, Standard, Premium |
| Transport | Economy, Standard, Premium |
| Accommodation | Budget, Standard, Luxury |

> Destination prices are sample estimates stored in JSON files. They are not live market prices or guaranteed travel quotations.

---

## 🧱 UML Class Diagram

The following UML diagram presents the main classes and their relationships in the Smart Life Planner application.

```mermaid
classDiagram
    class SmartLifePlanner {
        +run()
        +show_main_menu()
    }

    class Destination {
        +name
        +region
        +destination_type
        +transport_cost_per_person
        +accommodation_cost_per_room_per_night
        +food_cost_per_person_per_day
    }

    class Trip {
        +destination
        +budget
        +travellers
        +days
        +nights
        +category
    }

    class TripPlanner {
        +plan_trip()
    }

    class TripCostCalculator {
        +calculate_cost()
    }

    class TripFeasibilityChecker {
        +check_feasibility()
    }

    class TripOptimizer {
        +suggest_alternatives()
    }

    class ItineraryGenerator {
        +generate_itinerary()
    }

    class TripManager {
        +confirm_trip()
        +modify_trip()
        +cancel_trip()
    }

    class Expense {
        +description
        +amount
        +category
        +expense_date
    }

    class Budget {
        +income
        +planned_expenses
        +actual_expenses
        +calculate_savings()
        +calculate_overspending()
    }

    class MonthlyBudgetManager {
        +create_budget()
        +update_budget()
        +manage_expenses()
    }

    class ReportGenerator {
        +generate_report()
    }

    class PDFReportGenerator {
        +generate_trip_pdf()
        +generate_budget_pdf()
    }

    SmartLifePlanner --> TripPlanner
    SmartLifePlanner --> MonthlyBudgetManager
    SmartLifePlanner --> ReportGenerator

    TripPlanner --> Destination
    TripPlanner --> Trip
    TripPlanner --> TripCostCalculator
    TripPlanner --> TripFeasibilityChecker
    TripPlanner --> TripOptimizer
    TripPlanner --> ItineraryGenerator
    TripPlanner --> TripManager

    Trip --> Destination
    MonthlyBudgetManager --> Budget
    Budget --> Expense
    ReportGenerator --> PDFReportGenerator
```

---

## 🧠 Topic Key Points — Python Concepts

This project demonstrates the following programming concepts:

| No. | Topic | How It Is Used |
|---|---|---|
| 1 | Variables | Store application data |
| 2 | Data Types | Store strings, numbers and Boolean values |
| 3 | Operators | Perform calculations and comparisons |
| 4 | Conditional Statements | Handle menus and decisions |
| 5 | Loops | Repeat menus and process records |
| 6 | Functions | Organize reusable operations |
| 7 | Parameters | Pass information to functions |
| 8 | Return Values | Return calculated results |
| 9 | String Formatting | Display readable reports |
| 10 | Lists | Store collections of records |
| 11 | Tuples | Store fixed collections of values |
| 12 | Dictionaries | Store structured information |
| 13 | Sets | Handle unique values |
| 14 | List Comprehensions | Process collections efficiently |
| 15 | OOP | Organize the application into classes |
| 16 | Constructors | Initialize class objects |
| 17 | Encapsulation | Keep data and related methods together |
| 18 | File Handling | Read and write application data |
| 19 | JSON | Save and load persistent records |
| 20 | Exception Handling | Handle runtime errors |
| 21 | Input Validation | Prevent invalid user input |
| 22 | Collections Module | Use specialized data structures |
| 23 | Modular Programming | Separate code into different files |
| 24 | Pytest | Test application functionality |

### Important OOP Classes

| Class | Responsibility |
|---|---|
| `Destination` | Stores destination information |
| `Trip` | Stores trip details |
| `TripPlanner` | Controls trip planning |
| `TripCostCalculator` | Calculates travel expenses |
| `TripFeasibilityChecker` | Checks budget feasibility |
| `TripOptimizer` | Finds affordable alternatives |
| `ItineraryGenerator` | Creates day-wise itineraries |
| `TripManager` | Manages trip confirmation and changes |
| `Expense` | Stores individual expenses |
| `Budget` | Manages monthly budget data |
| `MonthlyBudgetManager` | Handles budget operations |
| `ReportGenerator` | Manages report-related operations |
| `PDFReportGenerator` | Generates PDF reports |
| `SmartLifePlanner` | Controls the main application |

---

## 💾 Data Management and Storage

The application uses JSON files for persistent data storage.

| File | Purpose |
|---|---|
| `destinations.json` | Stores destination information |
| `trips.json` | Stores trip records |
| `budgets.json` | Stores monthly budgets and expenses |
| `developer.json` | Stores developer information |

### Data Management Features

- Load saved records when the application starts.
- Save updated information in JSON files.
- Initialize missing data files when required.
- Handle corrupted JSON data.
- Separate data storage from application logic.

---

## 📄 PDF Report Generation

The application uses **ReportLab** to generate PDF reports.

### Trip PDF Report

Includes:

- Unique report ID
- Report generation date
- Destination and trip details
- Number of travellers
- Travel preferences
- Cost breakdown
- Total estimated cost
- Per-person cost
- Budget feasibility
- Day-wise itinerary
- Developer information in the footer

### Monthly Budget PDF Report

Includes:

- Month and budget type
- Monthly income
- Planned expenses
- Actual expenses
- Individual expense descriptions and dates
- Category-wise comparison
- Total planned and actual spending
- Remaining balance
- Savings or overspending
- Developer information in the footer

Generated PDF files are saved in the `reports/` directory.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OOP | Application architecture |
| JSON | Data storage |
| ReportLab | PDF generation |
| Pytest | Automated testing |
| Collections | Data handling |
| HTML | Website structure |
| CSS | Website design |
| JavaScript | Website interactivity |
| Git | Version control |
| GitHub | Repository hosting |
| GitHub Pages | Static website hosting |
| Visual Studio Code | Development environment |

---

## 📂 Project Structure

```text
python-smart-life-planner/
│
├── main.py
├── index.html
├── README.md
├── requirements.txt
├── .gitignore
│
├── config/
│   └── developer.json
│
├── models/
│   ├── __init__.py
│   ├── destination.py
│   ├── expense.py
│   ├── trip.py
│   └── budget.py
│
├── services/
│   ├── __init__.py
│   ├── trip_planner.py
│   ├── trip_calculator.py
│   ├── feasibility_checker.py
│   ├── trip_optimizer.py
│   ├── itinerary_generator.py
│   ├── trip_manager.py
│   ├── budget_manager.py
│   └── report_generator.py
│
├── utils/
│   ├── __init__.py
│   ├── validators.py
│   ├── calculations.py
│   └── data_manager.py
│
├── pdf/
│   ├── __init__.py
│   └── pdf_generator.py
│
├── data/
│   ├── destinations.json
│   ├── trips.json
│   └── budgets.json
│
├── reports/
│   └── .gitkeep
│
└── tests/
    ├── __init__.py
    ├── test_trip_planner.py
    ├── test_trip_calculator.py
    ├── test_feasibility_checker.py
    ├── test_trip_optimizer.py
    ├── test_budget_manager.py
    ├── test_validators.py
    ├── test_data_manager.py
    └── test_pdf_generator.py
```

---

## ⚙️ Installation and Execution

### System Requirements

- Python 3.10 or later
- pip package manager
- Visual Studio Code (recommended)
- Git (for cloning the repository)

### Step 1 — Clone the Repository

```bash
git clone https://github.com/meesam-ali-sherazi/python-smart-life-planner.git
```

### Step 2 — Open the Project Folder

```bash
cd python-smart-life-planner
```

### Step 3 — Create a Virtual Environment (Recommended)

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### Step 4 — Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 5 — Run the Application

```bash
python main.py
```

If your system uses `python3`, run:

```bash
python3 main.py
```

### Step 6 — Run Automated Tests

```bash
python -m pytest -v
```

---

## 🖥️ Application Output

### Main Menu

```text
=========================================
          SMART LIFE PLANNER
=========================================

1. Pakistan Trip Planner
2. Monthly Budget Manager
3. Previous Reports
4. Developer Information
5. Exit

Enter your choice:
```

### Example Trip Calculation

Example input:

| Input | Value |
|---|---:|
| Destination | Murree |
| Budget | PKR 80,000 |
| Travellers | 4 |
| Days | 3 |
| Nights | 2 |
| Trip Category | Standard |
| Transport | Standard |
| Accommodation | Standard |
| Departure City | Sahiwal |

Previously recorded example calculation:

| Cost Component | Amount |
|---|---:|
| Transportation | PKR 20,000 |
| Accommodation | PKR 24,000 |
| Food | PKR 24,000 |
| Activities / Miscellaneous | PKR 6,000 |
| Emergency Allowance | PKR 7,400 |
| **Total Estimated Cost** | **PKR 81,400** |
| Available Budget | PKR 80,000 |
| **Budget Shortage** | **PKR 1,400** |

The planner also suggested affordable alternatives in that example:

| Alternative | Estimated Cost |
|---|---:|
| Lahore | PKR 72,160 |
| Islamabad | PKR 77,440 |

*These are recorded sample outputs from the project, not live travel quotations.*

---

## 📸 Screenshots Gallery

Add actual screenshots of your running project in a folder named `screenshots/` in the repository.

Recommended screenshots:

| Screenshot | Suggested File Name |
|---|---|
| Website homepage | `screenshots/website-home.png` |
| Application main menu | `screenshots/main-menu.png` |
| Trip planning result | `screenshots/trip-result.png` |
| Affordable alternatives | `screenshots/alternatives.png` |
| Monthly budget summary | `screenshots/budget-summary.png` |
| Generated PDF report | `screenshots/pdf-report.png` |

After uploading the screenshots, add them here using Markdown:

```markdown
### Website Homepage
![Website Homepage](screenshots/website-home.png)

### Application Main Menu
![Application Main Menu](screenshots/main-menu.png)

### Trip Planning Result
![Trip Planning Result](screenshots/trip-result.png)

### Monthly Budget Summary
![Monthly Budget Summary](screenshots/budget-summary.png)

### PDF Report
![PDF Report](screenshots/pdf-report.png)
```

> Screenshot files must actually exist in the repository before their images will display on GitHub.

---

## 🧪 Test Cases and Results

The project uses **pytest** for automated testing. The following test cases describe important functional and edge-case scenarios.

### Test Case Matrix

| ID | Test Scenario | Expected Result | Recorded Result |
|---|---|---|---|
| TC-01 | Valid trip inputs | Calculate trip cost | Manual example calculated |
| TC-02 | Budget exactly equals trip cost | Show exact-budget status | Pending execution |
| TC-03 | Trip cost exceeds budget | Show budget shortage | Manual example: PKR 1,400 shortage |
| TC-04 | Affordable alternatives | Suggest options within budget | Manual example: Lahore and Islamabad |
| TC-05 | Zero-night trip | Accept zero nights | Pending execution |
| TC-06 | Negative budget | Reject invalid input | Pending execution |
| TC-07 | Invalid traveller count | Reject invalid input | Pending execution |
| TC-08 | Create monthly budget | Save monthly budget | Manual test completed |
| TC-09 | Add planned expenses | Store planned categories | Manual test completed |
| TC-10 | Add actual expenses | Store actual expenses | Manual test completed |
| TC-11 | Update actual expense | Update expense amount | Manual test completed |
| TC-12 | Update monthly income | Save new income | Manual test completed |
| TC-13 | Overspending calculation | Identify overspending | Manual example: PKR 10,000 |
| TC-14 | Missing JSON file | Handle missing file safely | Pending execution |
| TC-15 | Corrupted JSON file | Handle invalid JSON safely | Pending execution |
| TC-16 | Generate trip PDF | Create trip report | PDF generation previously successful |
| TC-17 | Generate budget PDF | Create budget report | PDF generation previously successful |
| TC-18 | Invalid menu option | Show validation message | Pending execution |

### Recorded Manual Test Examples

**Budget Manager Example 1**

| Item | Amount |
|---|---:|
| Monthly Income | PKR 80,000 |
| Planned Utilities | PKR 10,000 |
| Planned Groceries | PKR 20,000 |
| Actual Electricity Bill | PKR 5,000 |
| Actual Monthly Grocery | PKR 12,000 |
| Total Actual Expenses | PKR 17,000 |
| Remaining Balance | PKR 63,000 |

After updating the electricity bill from PKR 5,000 to PKR 7,000, the remaining balance became PKR 61,000.

**Budget Manager Example 2 — Overspending**

| Item | Amount |
|---|---:|
| Monthly Income | PKR 50,000 |
| Planned Shopping | PKR 70,000 |
| Actual Expenses | PKR 60,000 |
| Overspending | PKR 10,000 |

### Run Automated Tests

Run the complete test suite:

```bash
python -m pytest -v
```

Run a specific test file:

```bash
python -m pytest tests/test_budget_manager.py -v
```

Run tests with a short summary:

```bash
python -m pytest -q
```

> **Testing status:** The manual examples above were previously checked during development. The remaining cases are scenarios to verify. The final automated pass/fail count must be copied from the actual latest pytest run; it is not claimed here.

---

## 🔒 Validation and Error Handling

The application includes validation for important inputs and edge cases, including:

- Empty input values
- Invalid menu selections
- Non-numeric budget values
- Zero or negative budgets
- Invalid traveller counts
- Invalid trip durations
- Zero-night trips
- Nights greater than days
- Invalid destination selections
- Negative expense amounts
- Invalid planned expense amounts
- Missing JSON files
- Corrupted JSON data
- Missing report directories
- PDF generation errors
- Budget shortages
- Exact-budget situations
- Duplicate or invalid records

---

## 🚀 Future Enhancements

Possible future improvements:

- Live hotel and transportation prices
- Weather API integration
- Interactive destination maps
- Database connectivity
- User authentication
- Desktop graphical interface
- Online booking integration
- Cloud data synchronization
- Advanced financial analytics

---

## 👨‍💻 Author

<p align="center">
  <strong>Muhammad Meesam Ali Sherazi</strong><br>
  Python Developer • Computer Science Graduate
</p>

| Detail | Information |
|---|---|
| Author | Muhammad Meesam Ali Sherazi |
| GitHub | [@meesam-ali-sherazi](https://github.com/meesam-ali-sherazi) |
| Repository | [Smart Life Planner](https://github.com/meesam-ali-sherazi/python-smart-life-planner) |
| Project Type | Python Programming / OOP |
| Project Focus | Trip Planning and Monthly Budget Management |

---

## ⭐ Final Note

Smart Life Planner combines travel planning and personal finance management in one practical application.

It demonstrates how Python programming concepts can be used to solve everyday problems through structured code, intelligent calculations, data management, validation, testing and professional reporting.

<p align="center">
  **PLAN YOUR TRIPS • CONTROL YOUR EXPENSES • BUILD A SMARTER LIFE**
</p>
