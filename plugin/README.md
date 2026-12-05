# ERP Analytics for Claude

Ask Claude questions about your ERP data in plain language and get reports and analytics back. The plugin connects Claude to your ERP SQL Server database through a **read-only** connection, so Claude can look at your data but can never change it.

## What you can ask

- "Show monthly sales for 2025."
- "Who owes us the most money?"
- "Give me a salesman report."
- "What are our top selling items this year?"
- "Show the trial balance."
- "Which items have the highest stock on hand?"

Claude finds the right tables, writes the query, runs it, and presents the result as a table with a short summary.

## Setup

1. Install the plugin in Claude Code:
   ```
   /plugin install code7 --marketplace EBSOR/Claude
   ```
2. Open the plugin options and fill in:
   - **ERP MCP Server URL**: the endpoint of the ERP server (for example `https://your-domain.com/mcp`).
   - **Access Token**: the encrypted connection token provided by your ERP vendor. Keep it private. It is stored as a secret.
3. Start a new Claude session and ask a question about your ERP data.

## What is included

| Tool | What it does |
|---|---|
| `list_tables` | Lists the tables and views in your ERP database. |
| `describe_table` | Shows the columns, types and foreign keys of a table. |
| `run_query` | Runs a single read-only SELECT query and returns up to 500 rows. |

The plugin also includes the `erp-analytics` skill, which teaches Claude how your ERP data is organised (sales, purchases, stock, receivables, payables and the general ledger) and how to build common reports.

## Safety and privacy

- **Read-only.** Only a single `SELECT` statement is accepted. Updates, deletes, inserts, schema changes, stored procedures and cross-server queries are blocked, and the database login you are given should only have read permission.
- **Limits.** Each query returns at most 500 rows and stops after 30 seconds.
- **Encrypted connection.** Your database connection details are held in an encrypted token and are only decrypted in memory to run a query. They are never written to logs.
- **Sensitive data.** The skill is instructed never to read password, login or session columns.
- Query results are shared with Claude in your conversation so it can answer your question. Do not connect a database you are not permitted to analyse with Claude.

## Limitations

- Report quality depends on your data. For example, if cost fields are empty, gross margin cannot be calculated reliably, and Claude will say so.
- Only SQL Server databases are supported.

## Support

Contact your ERP vendor for a connection token or for help with setup.
