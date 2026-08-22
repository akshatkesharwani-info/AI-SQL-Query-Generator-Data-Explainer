AI SQL Query Generator + Data Explainer

Problem: SQL is one of the most valuable analyst skills, but not every business stakeholder knows it. This project lets anyone query a database in plain english safely.

What it does:

Automatically detects the schema of any SQLite database (no hardcoded table/column names — works on any dataset you point it at)
Converts a plain english question into a validated SQL query
Explains the generated query in simple terms
Reviews the query for performance issues (missing indexes, SELECT *, unnecessary subqueries) and suggests fixes

Safety first: every generated query is checked before running — only SELECT / WITH...SELECT (read-only) queries are allowed. Write/DDL statements (INSERT, UPDATE, DELETE, DROP, ALTER) are blocked automatically, since AI-generated SQL should never run unchecked against a real database.

Dataset: Online Retail dataset (UK e-commerce transactions, ~540K rows)
Tech: Python, SQLite, pandas, Cerebras/Groq API
