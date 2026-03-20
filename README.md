# Budget & Savings Tracker

A comprehensive personal finance management system built for **Obsidian** with interactive budget tracking and savings goal projections.

## Overview

This repository contains an integrated budgeting and savings planning system that combines:
- **Monthly budget tracking** with income and expense management
- **Savings goal projections** with compound interest calculations
- **Multi-scenario analysis** (pessimistic, expected, optimistic)
- **Multi-language support** (English and Hungarian)

All calculations run directly within your Obsidian vault using JavaScript, providing real-time insights into your financial situation.

## Prerequisites

This project requires **Obsidian** with the following:

### Required Plugins
- **Dataview Plugin** — Enables dynamic data processing and rendering within your notes
  - Install from Community Plugins: Search for "Dataview"

### Required Settings
- **Enable JavaScript queries** in Dataview settings
- **Enable inline JavaScript queries** in Dataview settings
   - Go to `Settings > Community Plugins > Dataview`

## File Structure

```
├── README.md                    # This file
├── LICENSE.md                   # MIT License
├── Budgeting.md                 # Monthly budget tracker
├── Savings.md                   # Savings goal calculator
└── lib/
    ├── budget-lib.md            # Budget calculation library
    ├── savings-lib.md           # Savings calculation library
    ├── lang-en.md               # English language strings
    └── lang-hu.md               # Hungarian language strings
```

## Using This System

### Budgeting.md

Monthly budget tracker that helps you manage income and expenses.

**How to use:**
1. Edit the YAML frontmatter to input your current financial state (accounts, balances, etc.)
2. Add your income sources in the `incomeData` array
3. List your expenses in the `expenses_manual` array
4. The system automatically calculates:
   - Total income and expenses
   - Remaining budget for the month
   - Daily budget targets
   - Cash flow analysis

### Savings.md

Savings goal calculator with compound interest projections.

**How to use:**
1. Configure your savings target in the YAML frontmatter:
   - `target_year` and `target_month` — When you want to reach your goal
   - `current_capital` — Your starting savings
   - `monthly_savings` — How much you plan to save each month
   - `savings_target` — Your total savings goal
   - `interest_worst`, `interest_expected`, `interest_best` — Interest rate scenarios

2. The system calculates projections under three scenarios:
   - **Pessimistic** (worst-case interest rate)
   - **Expected** (average interest rate)
   - **Optimistic** (best-case interest rate)

3. Displays detailed analysis including:
   - Future value of your capital
   - Accumulated savings growth
   - Whether you'll reach your target
   - Required adjustments to your plan

## Technical Details

### Calculation Notes

- **Savings calculations** assume quarterly interest payouts that are automatically reinvested
- Monthly interest rates are derived from annual coupon rates
- **Monthly savings** are calculated as end-of-month payments (ordinary annuity)
- **Safety margin** allows you to add a buffer to your savings target

### Language Support

Each calculation page includes a language setting:
- Set `language: en` for English
- Set `language: hu` for Hungarian

Language strings are loaded from `lib/lang-en.md` and `lib/lang-hu.md` respectively.

## How It Works

Each markdown file uses **dataviewjs** code blocks to:
1. Load shared calculation libraries from `lib/`
2. Read configuration from the YAML frontmatter
3. Execute JavaScript calculations
4. Render formatted HTML tables and charts with results

All processing happens within Obsidian—no external services are required.

## Setup Instructions

1. **Clone or download** this repository into your Obsidian vault
2. **Install Dataview plugin** if not already installed
3. **Enable Inline JavaScript**:
   - Open Obsidian Settings
   - Go to `Community Plugins > Dataview`
   - Toggle `Enable JavaScript queries` ON
   - Toggle `Enable inline JavaScript queries` ON
4. **Open `Budgeting.md` or `Savings.md`** to see the system in action
5. **Edit the YAML frontmatter** with your personal financial data

## Example Data

The files currently contain example data for demonstration purposes. Replace with your actual financial information:

- Update income sources and amounts
- Input your actual expenses and payment dates
- Configure your savings goals and current capital
- Set realistic interest rate scenarios

## Notes for Users

- All calculations refresh automatically when you modify the YAML frontmatter
- Changes take effect immediately—no need to save or reload
- The system preserves your data within the vault
- Use the frontmatter to input data, never edit JavaScript code directly
- The `lib/` folder contains shared functions used by both main files

## License

This project is licensed under the MIT License.

See [LICENSE.md](LICENSE.md) for the full license text.
