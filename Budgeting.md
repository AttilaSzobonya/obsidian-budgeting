---
year: 2026
month: 3
cash_person_a: 15000
cash_person_b: 8000
main_account: 1250000
daily_budget: 180000
credit_card_available: 320000
savings_deposit: 450000
car_budget: 120000
cash_savings: 60000
benefits_card: 25000
daily_budget_wish: 20000
---

```dataviewjs
/* ----- LOAD SHARED LIBRARY ----- */
const lib = Function(await dv.io.load("lib/budget-lib.md"))();

/* ----- DATA INPUT ----- */
const credit_card_limit = 500000;

const incomeData = [
  {
	  source: "Salary",
	  amount: 750000
  },
  {
	  source: "Freelance",
	  amount: 120000
  },
  {
	  source: "Rental Income",
	  amount: 85000
  },
  {
	  source: "Family Support",
	  amount: 30000
  },
  {
	  source: "Other",
	  amount: 15000
  }
];

const tithe_paid = false;

const expenses_manual = [
  { 
	  name: "Rent", 
	  date: "01",
	  amount: 260000, 
	  paid: true
  },
  { 
	  name: "Utilities",
	  date: "03",
	  amount: 45000, 
	  paid: true
  },
  { 
	  name: "Internet",
	  date: "05",
	  amount: 10000,
	  paid: true
  },
  {
	  name: "Insurance",
	  date: "08",
	  amount: 28000,
	  paid: true
  },
  {
	  name: "Public Transport Pass",
	  date: "10",
	  amount: 24000,
	  paid: true
  },
  {
	  name: "Groceries Top-up",
	  date: "12",
	  amount: 70000,
	  paid: true
  },
  {
	  name: "School Program",
	  date: "15",
	  amount: 18000,
	  paid: false
  },
  { 
	  name: "Streaming Services",
	  date: "16",
	  amount: 6000,
	  paid: true
  },
  { 
	  name: "Medical",
	  date: "20",
	  amount: 22000,
	  paid: true
  },
  { 
	  name: "Car Maintenance",
	  date: "22",
	  amount: 40000,
	  paid: true
  },
  {
	  name: "Emergency Buffer",
	  date: "25",
	  amount: 30000,
	  paid: true
  },
];

const expectedIncome = [
  {
	  source: "Tax Refund",
	  amount: 40000,
	  received: true
  },
  {
	  source: "Expense Reimbursement",
	  amount: 25000,
	  received: true
  },
  {
	  source: "Freelance Invoice",
	  amount: 80000,
	  received: true
  },
  {
	  source: "Gift",
	  amount: 15000,
	  received: true
  },
  {
	  source: "Bonus",
	  amount: 50000,
	  received: true
  },
  {
	  source: "Marketplace Sale",
	  amount: 12000,
	  received: true
  },
  {
	  source: "Subscription Refund",
	  amount: 7000,
	  received: true
  },
  {
	  source: "Pending Transfer",
	  amount: 30000,
	  received: false
  }
];

/* ----- CALCULATE AND RENDER ----- */
const config = {
  incomeData,
  expenses_manual,
  tithe_paid,
  expectedIncome,
  credit_card_limit,
  language: 'hu',
  currentState: {
	  year: dv.current().year,
	  month: dv.current().month,
	  cash: [
		  { name: "Person A", amount: dv.current().cash_person_a || 0 },
		  { name: "Person B", amount: dv.current().cash_person_b || 0 }
	  ],
	  main_account: dv.current().main_account,
	  daily_budget: dv.current().daily_budget,
	  credit_card_available: dv.current().credit_card_available,
	  savings_account: [
		  { name: "Savings Deposit", amount: dv.current().savings_deposit || 0 },
		  { name: "Cash Savings", amount: dv.current().cash_savings || 0 },
		  { name: "Benefits Card", amount: dv.current().benefits_card || 0 },
		  { name: "Autó keret", amount: dv.current().car_budget || 0 }
	  ],
	  daily_budget_wish: dv.current().daily_budget_wish
  }
};

const calculations = lib.calculateBudget(config);
await lib.renderBudget(dv, config, calculations);
```