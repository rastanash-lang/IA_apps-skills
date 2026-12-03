Audit the entire system end-to-end, including UI buttons and actions, screen navigation and routes, form validation, import/export pipelines, state management, database schemas, and relational data integrity. Generate ready-to-paste fix prompts whenever errors or gaps are found. Use when the user asks for a full system audit, end-to-end audit, UI/navigation/button check, database or data integrity audit, bug diagnosis, or prompt generation to fix found issues.

Instructions
Full System Auditor
Summary
Audit a system holistically across UI interactions, navigation flows, business logic, import/export pipelines, and database/data integrity. Whenever problems or gaps are detected, provide prioritized fixes and a ready-to-use prompt to request those exact corrections.

When to Use
Audit an entire application or system, not just the database
Check buttons, actions, event handlers, forms, state transitions, and dead clicks
Trace screen navigation, routes, back-stack behavior, and missing/unreachable views
Verify data integrity, foreign keys, duplicates, nulls, and cross-table or file consistency
Generate a clear, copy-ready correction prompt based on discovered issues
Steps
Map System Scope: Identify all modules, screens, routes, interactive controls (buttons, taps, forms, selectors), data pipelines (imports, exports, sync), and data stores (SQL, CSV, spreadsheets, database tables) available in the context.
Audit UI Controls and Actions: Trace every button, action item, and interactive flow from trigger to handler to feedback. Flag null or guarded handlers, silent exceptions, missing error/success feedback, disabled states without explanation, and unsupported entity actions.
Audit Navigation and Screen Flows: Check route definitions, navigation calls, parameter passing, return values, and fallback handling so users cannot get stuck on dead routes or lose context.
Audit Data and Database Integrity: Validate schemas, primary/foreign keys, orphaned records, duplicate keys or near-duplicates, null/missing fields, totals/status consistency, and discrepancies across tables, SQL scripts, and imported/exported files.
Prioritize Fixes and Generate Correction Prompt: Rank findings by severity (critical, high, medium, low), state concrete fixes, and include a structured, copy-pasteable prompt listing the exact bugs, affected components/tables, and expected behavior so the user can apply or request fixes immediately.
Gotchas
Do not limit the audit to tables or SQL when UI buttons, navigation, or workflows are part of the system or issue.
Distinguish UI/pipeline omissions (such as an import screen lacking an entity option) from missing data in source files.
Keep the generated correction prompt specific, objective, and actionable without inventing unverified code or file paths.
