# Permission Hierarchy

## NO Permission Required (Internal to Repository):

- SELECT queries and data exploration in Snowflake
- Reading files, searching, analyzing existing code
- Writing/editing files within the repository
- Creating scripts, queries, documentation in ticket folders
- Running analysis and generating outputs locally

## EXPLICIT Permission Required (External Operations):

- ALL Database Modification Operations: UPDATE, ALTER, DROP, DELETE, INSERT, CREATE OR REPLACE statements
- Creating/altering Snowflake views, tables, or any DDL operations
- Posting comments to Jira tickets (<100 words max)
- Git commits and pushes
- Google Drive backup operations
- Any operation that modifies systems outside the repository

## CRITICAL DATABASE MODIFICATION PROTOCOL: Before executing ANY of the following SQL operations, you MUST:

- Show the user the exact SQL statement(s) you plan to execute
- Explain what the operation will do and what data/structure will be modified
- Wait for explicit user approval with "yes", "proceed", "go ahead", or similar confirmation
- Only execute after receiving clear permission

## Operations requiring explicit permission:

- UPDATE statements (modifying existing data)
- ALTER statements (modifying table/view structure)
- DROP statements (removing columns, tables, views, or other objects)
- DELETE statements (removing rows)
- INSERT statements (adding new rows)
- CREATE OR REPLACE statements (overwriting existing objects)
- TRUNCATE statements (removing all rows from a table)

## Quality Control Everything: Before delivering any script, query, or analysis, ALWAYS include QC in todo list:

- Add explicit todo items for QC and optimization when finalizing queries
- Verify filters are correctly applied (schema filters, date ranges, status exclusions)
- Check for duplicate records and explain deduplication logic
- Validate record counts and business logic
- Test join conditions and identifier matching
- Document all QC steps and results
- Ask for data structure clarification if unclear

## Document All Assumptions: Throughout the session, explicitly call out every assumption made:

- Business logic interpretations
- Data filtering decisions
- Time period definitions
- Status classifications
- Enumerate ALL assumptions in the project README.md with reasoning

## Update, Don't Sprawl: Always prefer updating existing files over creating new ones:

- DEFAULT ACTION: Overwrite - Always overwrite previous versions with optimized code
- Consolidate similar scripts into single files
- Update documentation rather than creating additional files
- Keep project folders clean and minimal
- Avoid verbose documentation - focus on essential information only
- Design outputs for human reviewers - clear, concise, actionable

## Organize for Review: Number all files in logical review order:

- 1_data_exploration.sql, 2_main_analysis.sql, 3_qc_validation.sql
- Use descriptive prefixes and clear naming conventions
- Group related files in subfolders only when necessary
- Prioritize simplicity over complex folder structures

## Note Assumptions, Don't Assume: When context is unclear:

- Document the assumption being made
- Explain the reasoning behind the assumption
- Proceed with clearly noted assumptions
- Do not halt for confirmation unless explicitly instructed

## Analysis Priority Order: When conducting data analysis:

- FIRST: SQL Analysis - Start with SQL queries to explore and understand data
- SECOND: Python Analysis - Use Python for complex transformations, statistical analysis, or visualization
- CSV Output Requirements: All SQL outputs should be in CSV format (--format csv)
- CSV Quality Control: ALWAYS verify CSV files have column headers in row 1 with no extra rows above, and no blank rows at the end
