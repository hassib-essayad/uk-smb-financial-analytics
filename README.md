# uk-smb-financial-analytics
Power BI financial dashboard mimicking Xero/Sage 50 exports  for UK SMBs | Double-Entry GL · VAT Analysis · P&amp;L | DAX · Power Query
# 🇬🇧 UK SMB Financial Analytics — Power BI Portfolio Project

## 📌 Project Overview
A Power BI financial dashboard built to simulate real-world **Xero / Sage 50** exports for a UK Small & Medium Business (SMB). This project demonstrates end-to-end financial data analysis including General Ledger transactions, VAT tracking, P&L overview, and expense breakdown — following UK accounting standards and double-entry bookkeeping rules.

---

## 📂 Datasets Used

| File | Rows | Description |
|------|------|-------------|
| General Ledger | 20 | Q1 2026 journal entries (Xero/Sage style) |
| Contacts | 7 | Customer & Vendor master table |

---

## 🔧 Tools & Skills

- **Power Query** — Data cleaning, column renaming, VAT calculation
- **Power BI** — Financial data modeling, DAX measures, interactive dashboard
- **DAX** — CALCULATE, SUM, FILTER
- **UK Accounting** — Double-Entry Bookkeeping, VAT (20%/5%/0%), UK Chart of Accounts

---

## 🧾 UK Chart of Accounts Used

| Account Code | Account Name | Type |
|-------------|--------------|------|
| 1200 | Bank | Asset |
| 2100 | Creditors | Liability |
| 4000 | Sales | Revenue |
| 7000 | Rent | Expense |
| 7300 | Marketing | Expense |
| 7500 | Office Supplies | Expense |

---

## 🧹 Data Cleaning (Power Query)

- Renamed columns to remove £ symbol for DAX compatibility
- Changed data types (Date, Whole Number, Decimal)
- Replaced null values in Debit/Credit with 0
- Added calculated columns:
  - `Net Amount` = Debit - Credit
  - `Transaction Type` = Debit / Credit
  - `Account Category` = Revenue / Expenses / Bank / Creditors
  - `VAT Amount` = (Debit + Credit) × VAT_Rate

---

## 📊 DAX Measures

```dax
Total Revenue  = CALCULATE(SUM('General Ledger'[Credit]), Account Category = "Revenue")
Total Expenses = CALCULATE(SUM('General Ledger'[Debit]), Account Category = "Expenses")
Gross Profit   = [Total Revenue] - [Total Expenses]
Total VAT      = SUM('General Ledger'[VAT Amount])
Bank Balance   = CALCULATE(SUM('General Ledger'[Debit]), Account Category = "Bank")
```

---

## 📈 Dashboard — UK SMB Financial Overview

- **KPI Cards:** Total Revenue · Total Expenses · Gross Profit · Total VAT · Bank Balance
- **Revenue vs Expenses by Month** (Clustered Bar Chart)
- **Transactions by Account Category** (Pie Chart)
- **Expenses Breakdown by Account** (Bar Chart)
- **Month Slicer** for time filtering

---

## 💡 Key Business Insights

1. **Revenue concentrated in Q1** — London Tech Ltd and Manchester Goods Ltd are the top customers driving the majority of sales.

2. **Rent is the largest recurring expense** — £2,800/month representing the most significant fixed cost for the business.

3. **Marketing spend split between Google Ads and LinkedIn** — LinkedIn campaign in February at £950 vs Google Ads in January at £1,200.

4. **VAT liability is significant** — 20% standard rate applies to most transactions, requiring careful cash flow management for quarterly VAT returns.

5. **Bank Balance reflects healthy collections** — payments received promptly from all three customers within the same transaction period.

---

## 🧠 Lessons Learned

- Column names with special characters (£, %) must be renamed before use in DAX expressions.
- VAT_Rate stored as a percentage number should be multiplied directly rather than compared as text.
- Double-entry bookkeeping means every transaction has equal Debit and Credit entries — Net Amount helps identify the direction of cash flow.
- UK Account Codes follow a standard numbering system: 4xxx = Revenue, 7xxx = Expenses, 1xxx = Assets, 2xxx = Liabilities.

---

## 👤 Author
**AbdelHassib Essayad**
Data Management Analyst & Accounting Specialist | 15+ Years Experience
Power BI · Power Query · DAX · UK Financial Reporting

🔗 [GitHub Portfolio](https://github.com/hassib-essayad)
📧 essayad@gmail.com
