---
name: erp-analytics
description: Build reports and data analytics from the user's ERP SQL Server database. Use when the user asks for sales, stock, receivables, purchase or other business reports and figures from their ERP.
---

# ERP analytics

The `erp` MCP server gives read-only access. Never attempt writes.

## Workflow
1. Call `list_tables`, then `describe_table` on the relevant tables before writing SQL.
2. Write a single T-SQL SELECT. Prefer aggregates, `TOP`, and date filters. Results are capped at 500 rows.
3. Present results as a clear table plus a short insight summary; state the date range and filters used.

## Rules
- Only one SELECT per `run_query` call. No temp tables, no procedures.
- If a query errors, read the message, adjust, and retry once before asking the user.
- Do not expose raw personal data unless the user asked for it.

## Sensitive data
- Never select password, login or session columns (e.g. `Receivable.CUSTOMER.CUST_LOGIN_PWD`, `CUST_SESSION_ID`, `BRANCH.USERS_INFO` credentials). Refuse if asked.

## ERP schema notes
Full list of populated tables and their columns: `references/schema.md` (read it with grep for the table you need; it is large).
Names below are inferred from column naming; confirm with `describe_table` and a `TOP 5` sample before relying on them.

| Schema | Module |
|---|---|
| Inventory | Items, sales, purchases, stock ledger, transfers, adjustments, POS transactions (largest) |
| GL | General ledger: chart of accounts, journal headers/details, cash transactions |
| Receivable / Payable | Customer and supplier masters, groups, credit limits |
| BRANCH | Branch-level customer/item/user masters |
| POS | POS invoice headers |
| HR, Assets, Production, PROJECTS | Mostly empty in this database |

### Key tables
- Sales: `Inventory.SALES_HDR` (`SAL_DOC_NO`, `SAL_DATE`, `SAL_CUST_CODE`, `SAL_TOTAL`, `SAL_NET`, `SAL_PAID`, `SAL_DELETED`, `SAL_POSTED`, `SAL_BRN_ID`) with lines in `Inventory.SALES_DTL` (`SALD_DOC_NO`, `SALD_ITEM_CODE`, `SALD_INV_QTY`, `SALD_NET_PRICE`, `NET_TOTAL`, `BASE_UNIT_COST`). Join on doc number plus branch id. Payments: `Inventory.SALES_PAYMENTS`. Returns: `SALES_RET_HDR/DTL`.
- Purchases: `Inventory.PURCHASE_HDR` (`PUR_DOC_NO`, `PUR_DATE`, `PUR_SUP_CODE`, `PUR_NET`, `PUR_PAID`, `PUR_DELETED`) and `PURCHASE_DTL`.
- Items: `Inventory.ITEM_MASTER` (`ITEM_CODE`, `ITEM_NAME_FOR`, `ITEM_CURRENT_STOCK`, `ITEM_CURRENT_COST`, `ITEM_INACTIVE`).
- Stock movement: `Inventory.STOCK_LEDGER` (`SLD_ITEM_CODE`, `SLD_QTY_IN`, `SLD_QTY_OUT`, `SLD_DOC_DATE`, `SLD_STOCK_AFT`).
- Customers: `Receivable.CUSTOMER` (`CUST_CODE`, `CUST_NAME_FOR`, `CUST_CLIMIT`, `CUST_BALANCE`); suppliers: `Payable.SUPPLIER` (`SUP_CODE`, `SUP_NAME_FOR`, `SUP_BALANCE`, aging `SUP_AG_30/60/90/O9`).
- Accounting: `GL.ACC_LEDGER_HDR` (`LGR_DOC_NO`, `LGR_DATE`, `LGR_POSTED`) and `GL.ACC_LEDGER_DTL` (`LGD_ACC_CODE`, `LGD_DEBIT`, `LGD_CREDIT`), accounts in `GL.CHART_ACC`.

### Verified data facts (tested on CODE7_own)
- `SAL_DELETED` is NULL for live rows and 1 for deleted: always filter `ISNULL(SAL_DELETED,0)=0`. `SAL_POSTED` is 1 for nearly all rows; a handful of recent ones are unposted.
- Sales data runs 2022-09 to 2025-06, with only a few documents after that. Say so when a user asks for "this month".
- The ledger balances (total debit = total credit, about 24.44M). Account names are `GL.CHART_ACC.ACC_NAME_FOR`.
- `ITEM_MASTER.ITEM_CURRENT_STOCK` is NULL on every row: do not use it.
- `SALES_DTL.BASE_UNIT_COST` is 0 on many lines, so margin from it is unreliable; say so.
- Item `1016` ("SALES ALRABIE") is a catch-all item and dominates item rankings; mention it or exclude it.
- One customer name can have several codes (e.g. "ToYou" under 00002, 00003, 00004): group by code, then note duplicates.
- Joining `SALES_HDR`, `SALES_DTL` and `ITEM_MASTER` over all dates exceeds the 30s timeout. Aggregate `SALES_DTL` first, filter by date with `EXISTS` on the header, then join item names.

### Report recipes (tested)
- **Sales by period:**
  `SELECT FORMAT(SAL_DATE,'yyyy-MM') m, COUNT(*) n, SUM(SAL_NET) net FROM Inventory.SALES_HDR WHERE ISNULL(SAL_DELETED,0)=0 GROUP BY FORMAT(SAL_DATE,'yyyy-MM') ORDER BY m DESC`
- **Top items (date-limited):**
  `SELECT TOP 10 x.SALD_ITEM_CODE, i.ITEM_NAME_FOR, x.qty, x.tot FROM (SELECT d.SALD_ITEM_CODE, SUM(d.SALD_INV_QTY) qty, SUM(d.NET_TOTAL) tot FROM Inventory.SALES_DTL d WHERE EXISTS (SELECT 1 FROM Inventory.SALES_HDR h WHERE h.SAL_DOC_NO=d.SALD_DOC_NO AND h.SAL_BRN_ID=d.SALD_BRN_ID AND ISNULL(h.SAL_DELETED,0)=0 AND h.SAL_DATE>='2025-01-01') GROUP BY d.SALD_ITEM_CODE) x LEFT JOIN Inventory.ITEM_MASTER i ON i.ITEM_CODE=x.SALD_ITEM_CODE ORDER BY x.tot DESC`
- **Receivable outstanding:**
  `SELECT TOP 10 SAL_CUST_CODE, MAX(SAL_CUST_NAME) nm, SUM(SAL_NET-SAL_PAID) outst FROM Inventory.SALES_HDR WHERE ISNULL(SAL_DELETED,0)=0 AND SAL_IS_CASH=0 GROUP BY SAL_CUST_CODE ORDER BY outst DESC`
- **Stock on hand:**
  `SELECT SLD_ITEM_CODE, SUM(SLD_QTY_IN)-SUM(SLD_QTY_OUT) onhand FROM Inventory.STOCK_LEDGER GROUP BY SLD_ITEM_CODE` (join `ITEM_MASTER` for names).
- **Trial balance:**
  `SELECT d.LGD_ACC_CODE, MAX(a.ACC_NAME_FOR) nm, SUM(d.LGD_DEBIT) dr, SUM(d.LGD_CREDIT) cr FROM GL.ACC_LEDGER_DTL d LEFT JOIN GL.CHART_ACC a ON a.ACC_CODE=d.LGD_ACC_CODE GROUP BY d.LGD_ACC_CODE ORDER BY d.LGD_ACC_CODE`
- **Gross margin:** not reliable from `BASE_UNIT_COST` (often 0). Offer revenue-only reports, or ask the user which cost source to trust.
